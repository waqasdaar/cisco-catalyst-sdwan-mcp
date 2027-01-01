# Cisco Catalyst SD-WAN MCP Server

[![Version](https://img.shields.io/badge/version-1.4.0-blue.svg)](https://github.com/waqasdaar/cisco-catalyst-sdwan-mcp)
[![CI](https://github.com/waqasdaar/cisco-catalyst-sdwan-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/waqasdaar/cisco-catalyst-sdwan-mcp/actions/workflows/ci.yml)


A [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **Cisco Catalyst SD-WAN Manager (vManage)**. It lets AI assistants such as OpenChamber/OpenCode, GitHub Copilot in VS Code and Visual Studio, Cursor and Claude query the SD-WAN fabric in natural language: devices, control plane, OMP, BFD, routing, templates, policies, alarms and the rest of the vManage REST API.

All requests go through vManage. The server never connects to routers directly.

- **171 MCP tools** (128 listed on a read-only server, 171 with writes enabled): 167 purpose-built tools, including fabric-wide health, BFD and TLOC checks in a single call, BGP, OSPF, OSPFv3, EIGRP, multicast (IGMP, PIM, MFIB) and IPv6 monitoring and configuration (UX 2.0 features and UX 1.0 templates/policy objects), CLI add-on configuration (for example RIP/RIPng), UX 2.0 configuration, policy and topology groups (read, preview, create, change, associate devices, set variables, deploy), feature profiles and the network hierarchy (regions, areas, sites and their Cyber Vision network settings), plus 4 general tools that reach **every operation in the vManage OpenAPI spec** (4,128 operations on 26.2).
- **Every supported monitoring and troubleshooting API of SD-WAN Manager 26.2** (1.3.0). The Monitoring, Real-Time Monitoring and Troubleshooting operations of the 26.2 API (1,114 in the 26.2.1 spec) are each reachable through a dedicated tool: 933 through a tool or tool view, the rest excluded on purpose with the reason recorded (51 deprecated, 84 that change state or start sessions, 46 reads that return files, configuration text with secrets, or the data of a streaming session). See [Monitoring and troubleshooting](#monitoring-and-troubleshooting-sd-wan-manager-262-7).
- **Lean tool list.** Write tools are listed only when `VMANAGE_ALLOW_WRITE=true`, so a read-only server offers 128 tools, exactly VS Code's 128-tool limit (a further read tool would go over it, so new read features should become views of existing tools). The monitoring tools group their operations by `view` rather than one tool per endpoint; the read-only tool list is about 128 KB (108 KB in 1.2.0).
- **Service chaining and service insertion** (1.4.0). `get_service_insertion` lists service chain definitions, service-insertion attachments of UX 2.0 service profiles, their schema, and the traffic and data policy sequences that send traffic to a service; `run_device_diagnostic` traces the service path. See [Service chaining and service insertion](#service-chaining-and-service-insertion-1).
- **Read-only by default.** Operations that change configuration or state are disabled unless you enable them, and each call then needs explicit confirmation.
- **BGP, OSPF, OSPFv3 and EIGRP end to end.** Real-time neighbors, routes, interfaces, topology and LSDB; UX 2.0 feature reads and writes for SD-WAN and SD-Routing profiles; UX 1.0 feature templates (list, read, schema, create, update, delete, clone). Every BGP, OSPF and EIGRP operation in the 26.2 spec has a dedicated tool.
- **Multicast end to end.** IGMP, PIM, overlay multicast (topology, RPF, replicators, tunnels) and MFIB monitoring; UX 2.0 multicast features (read, schema, write); UX 1.0 IGMP, PIM and multicast templates. Every multicast operation in the 26.2 spec has a dedicated tool.
- **IPv6 end to end.** ND, neighbors, IPv6 routes, FIB, interface statistics, DHCPv6, NAT64, OMP IPv6 routes (also in `get_omp_routes` with `family: "ipv6"` or `"all"`), IPv6 ACL and SGACL counters; UX 1.0 IPv6 prefix lists, IPv6 ACLs and device-access policies (read, preview, write); UX 2.0 IPv6 trackers and tracker groups (read, schema, write). Every IPv6 operation in the 26.2 spec has a dedicated tool.
- **CLI add-ons for everything else.** RIP and RIPng have no vManage API, so they are configured as raw IOS XE CLI. Dedicated tools find, read, create, change and delete CLI add-on features (UX 2.0) and CLI add-on templates (UX 1.0); `contains: "router rip"` finds where a protocol is configured.
- **Validated against the spec.** Calls through the general tools are checked against the OpenAPI spec published by *your* vManage before they are sent.
- **Secrets are protected.** Endpoints that issue tokens, passwords, OTPs or credentials are blocked. Session IDs and CSRF tokens are redacted from responses. Passwords, secret hashes, keys and SNMP communities are masked in configuration, policy and topology group previews.
- **Fast and resilient.**
  - Logs in, loads the device list and the API spec in the background at startup, so the first question doesn't wait.
  - Uses Node's `undici` HTTP client with a pooled keep-alive connection set and one login shared across concurrent calls; the JWT is renewed in the background before it expires.
  - Combines identical concurrent requests and caps how many run against vManage at once.
  - Retries dropped connections and 429/502/503/504 with jittered backoff, honouring `Retry-After`.
  - Fails fast for 10 s after vManage proves unreachable, instead of every call waiting for a timeout.
  - Separate timeouts: real-time device queries get longer than inventory, configuration and statistics queries.
  - Caches the API spec on disk and short-lived lookups in a bounded memory cache; hostname lookups answer from the last device list while it refreshes in the background.
  - Returns compact JSON, and every list tool accepts `fields` and `filter` to return only what is needed.
  - Logs out session-cookie logins when the client disconnects, so they don't pile up against vManage's session limit.
- **Complete OMP route tables.** SD-WAN Manager returns at most about 4,000 rows of a real-time OMP route table and does not say when it cuts. `get_omp_routes` sends `vpn_id` and `prefix` to the Manager so the device narrows the table (a route beyond the cut can still be read), marks an answer at the limit with `manager_row_limit`, says whether the Manager applied the filters (`manager_filter`), and reads IPv6 OMP routes with `family` (1.2.0, [details](#large-omp-tables-sd-wan-managers-row-limit)).
- **Device names work everywhere.** Pass a hostname (`Branch-1`), system IP, UUID or serial number.
- **JWT authentication** (vManage 20.18.1+) with session-cookie fallback for older releases.

```mermaid
flowchart LR
  U(["User<br/>asks in plain language"])

  subgraph CLIENT["AI client"]
    A["GitHub Copilot · Claude · Cursor · OpenCode"]
  end

  subgraph MCP["catalyst-sdwan MCP server · Node.js"]
    direction TB
    T["Tool router<br/>167 dedicated + 4 general tools"]
    R["Name resolution<br/>hostname · system IP · UUID<br/>group · profile · hierarchy node"]
    G{"Write gate<br/>VMANAGE_ALLOW_WRITE<br/>+ confirm: true"}
    C["API catalog<br/>checks each call against the OpenAPI spec"]
    V["vManage client<br/>JWT login · cache · request dedupe<br/>retries · concurrency cap"]
    S["Response shaping<br/>fields · filter · count_by · paging"]
  end

  subgraph SDWAN["Cisco Catalyst SD-WAN"]
    M[("SD-WAN Manager<br/>vManage REST API")]
    D["Controllers · Validators · WAN edges"]
  end

  U --> A
  A -- "MCP over stdio" --> T
  T --> R --> G
  G -- "read or approved write" --> C --> V
  G -. "write refused" .-> A
  V == "HTTPS REST + JWT" ==> M
  M <--> D
  M -- "JSON" --> V --> S --> A
  A -- "answer" --> U
  M -. "OpenAPI spec, cached on disk" .-> C

  classDef user fill:#f472b6,stroke:#be185d,stroke-width:3px,color:#fff
  classDef client fill:#8b5cf6,stroke:#5b21b6,stroke-width:3px,color:#fff
  classDef core fill:#06b6d4,stroke:#0e7490,stroke-width:2px,color:#fff
  classDef gate fill:#facc15,stroke:#a16207,stroke-width:3px,color:#1f2937
  classDef net fill:#22c55e,stroke:#15803d,stroke-width:2px,color:#fff
  classDef mgr fill:#f97316,stroke:#c2410c,stroke-width:3px,color:#fff
  classDef dev fill:#3b82f6,stroke:#1d4ed8,stroke-width:2px,color:#fff

  class U user
  class A client
  class T,R,C,S core
  class G gate
  class V net
  class M mgr
  class D dev

  style CLIENT fill:#f5f3ff,stroke:#8b5cf6,stroke-width:2px,stroke-dasharray:6 4
  style MCP fill:#ecfeff,stroke:#06b6d4,stroke-width:2px
  style SDWAN fill:#fff7ed,stroke:#f97316,stroke-width:2px,stroke-dasharray:6 4

  linkStyle default stroke:#64748b,stroke-width:2px
  linkStyle 1 stroke:#8b5cf6,stroke-width:3px
  linkStyle 6 stroke:#ef4444,stroke-width:2px
  linkStyle 7 stroke:#f97316,stroke-width:4px
  linkStyle 9,10,11,12 stroke:#22c55e,stroke-width:3px
  linkStyle 13 stroke:#06b6d4,stroke-width:2px
```

A question goes from the AI client to the matching tool. The server resolves names to IDs, stops writes at the write gate unless they are enabled and confirmed, checks the call against the vManage API spec and sends it to SD-WAN Manager. The JSON reply is trimmed to the fields needed and returned to the assistant. For the components behind this flow, see [Architecture](#architecture).

---

## Contents

- [What you can achieve](#what-you-can-achieve)
- [Architecture](#architecture)
- [Quick start](#quick-start)
- [Versions and compatibility](#versions-and-compatibility)
  - [What's new in 1.4.0](#whats-new-in-140)
  - [What's new in 1.3.0](#whats-new-in-130)
  - [What's new in 1.2.0](#whats-new-in-120)
- [Supported functionality](#supported-functionality)
  - [General API tools](#general-api-tools-full-vmanage-api)
  - [Dedicated tools (full reference)](#dedicated-tools)
  - [Service chaining and service insertion](#service-chaining-and-service-insertion-1)
  - [Monitoring and troubleshooting (SD-WAN Manager 26.2)](#monitoring-and-troubleshooting-sd-wan-manager-262-7)
  - [Routing protocols: BGP, OSPF, OSPFv3, EIGRP](#routing-protocols-at-a-glance)
  - [Multicast (IGMP, PIM, MFIB)](#multicast-igmp-pim-overlay-multicast-mfib-10)
  - [OMP, and large OMP tables](#omp--overlay-management-protocol-9)
  - [IPv6](#ipv6-monitoring-policy-objects-trackers-11)
  - [CLI add-ons (RIP, RIPng, other CLI)](#cli-add-ons-rip-ripng-and-other-cli--ux-20-and-ux-10-10)
- [Installation](#installation)
- [Configuration](#configuration)
- [Integrating with MCP clients](#integrating-with-mcp-clients)
  - [OpenChamber / OpenCode](#openchamber--opencode)
  - [Visual Studio Code (GitHub Copilot)](#visual-studio-code-github-copilot)
  - [Visual Studio 2022](#visual-studio-2022)
  - [Cursor](#cursor)
  - [Claude Desktop](#claude-desktop)
  - [Claude Code](#claude-code)
  - [Windsurf](#windsurf)
  - [Docker](#docker)
- [Examples](#examples)
- [Security](#security)
- [Testing and verification](#testing-and-verification)
- [Troubleshooting](#troubleshooting)
- [Project structure](#project-structure)
- [License](#license)

---

## What you can achieve

Ask questions about your SD-WAN fabric in plain language and get answers built from live Manager data, without clicking through the GUI or writing API scripts.

| Use case | Example questions | Main tools |
|---|---|---|
| **Inventory and health** | "Is my fabric healthy?" "Which edges have high CPU?" "Is the Manager a cluster or single node?" | `get_fabric_health`, `list_devices`, `list_reachable_devices` |
| **Control-plane troubleshooting** | "Why is this edge missing control connections? Show the history." | `get_control_connections`, `get_control_connections_history`, `get_control_local_properties` |
| **Overlay routing (OMP)** | "Which TLOCs and routes does this site advertise in VPN 10?" | `get_omp_routes`, `get_omp_tlocs`, `get_omp_peers` |
| **OSPF and OSPFv3** | "Is OSPF running on Branch-2? Show its OSPFv3 neighbors. Which service profiles configure OSPF?" | `get_ospf_interfaces`, `get_ospf_neighbors`, `get_ospf_config` |
| **BGP** | "Which BGP neighbors does Hub-1 have in VPN 10? Which profiles configure BGP?" | `get_bgp_neighbors`, `get_bgp_routes`, `get_bgp_config` |
| **EIGRP** | "Is EIGRP running on Branch-3? Show its topology table. Which service profiles configure EIGRP?" | `get_eigrp_interfaces`, `get_eigrp_topology`, `get_eigrp_config` |
| **Multicast** | "Which IGMP groups has Branch-1 joined? Who are its PIM neighbors and RPs? Which service profiles configure multicast?" | `get_igmp_status`, `get_pim_status`, `get_mfib`, `get_multicast_config` |
| **IPv6** | "Which IPv6 routes does Branch-1 have in VPN 10? Show its IPv6 neighbors. Which IPv6 prefix lists and ACLs exist?" | `get_ipv6_status`, `get_ipv6_policy_status`, `get_ipv6_policy_object`, `get_ipv6_tracker` |
| **RIP, RIPng and other CLI** | "Which CLI add-ons configure RIP? Add an `ipv6 router rip` block to the Branch CLI profile." | `list_cli_addons`, `list_cli_templates`, `create_cli_addon`, `update_cli_addon` |
| **Routing changes (opt-in)** | "Create a BGP feature for AS 65001 and attach it to VPN 10." "Clone the OSPF-Branch template." | `create_bgp_feature`, `associate_bgp_feature`, `update_ospf_feature`, `clone_routing_template`, ... |
| **Data plane and transport** | "Are all BFD sessions in the fabric up? How many TLOCs does site 100 have?" | `get_fabric_bfd_status`, `get_fabric_tlocs`, `get_bfd_sessions`, `get_control_wan_interfaces` |
| **Application-aware routing** | "Show tunnel loss/latency/jitter and SLA classes." | `get_app_route_statistics`, `get_app_route_sla_class` |
| **Configuration audit (UX 2.0)** | "Which configuration group configures the branch sites? What would a deploy change?" | `list_config_groups`, `get_config_group`, `preview_config_group_device_config` |
| **Configuration, policy and topology group changes (UX 2.0, opt-in)** | "Add Branch-3 to Branch-CG, set its variables, preview and deploy." | `associate_group_devices`, `update_group_variables`, `preview_config_group_device_config`, `deploy_group` |
| **Network hierarchy (UX 2.0)** | "Show the regions, areas and sites. Which devices are in site 105? Which Cyber Vision centers are configured?" | `get_network_hierarchy`, `get_hierarchy_cybervision`, `create_hierarchy_cybervision` (opt-in) |
| **Templates and policies (UX 1.0)** | "Which device templates and centralized policies are in use? Which BGP, OSPF, EIGRP or PIM templates exist?" | `list_device_templates`, `get_attached_devices`, `list_policies`, `list_routing_templates` |
| **Operations** | "Any critical alarms? Certificates expiring? Is the Manager cluster healthy?" | `list_alarms`, `get_certificate_summary`, `get_cluster_status` |
| **Device health and hardware** | "Did Branch-1 reboot or crash? Any hardware alarms, SFP errors, licence or NTP problems?" | `get_device_system_realtime` (`reboot-history`, `crash-logs`, `hardware-alarms`, `sfp-diagnostic`, `ntp-status`, ...) |
| **Interfaces, WAN transports and access** | "Which interfaces on Branch-2 have errors or drops? How is its LTE signal? Any 802.1X failures?" | `get_device_interface_realtime` (`interface-errors`, `interface-queues`, `cellular-radio`, `dot1x-clients`, ...) |
| **IPsec, policy and security** | "Are the IKE sessions up? Which ACLs and ZBFW zone pairs drop traffic? Is UTD up to date?" | `get_device_security_realtime` (`ipsec-ike-sessions`, `policy-acl-counters`, `zbfw-drops`, `utd-engine-status`, ...) |
| **Tunnels, forwarding, QoS and app optimisation** | "Tunnel loss and FEC per tunnel? Is the route in the FIB? QFP drops? AppQoE status?" | `get_device_dataplane_realtime` (`tunnel-statistics`, `fib`, `qfp-drops`, `appqoe-status`, ...) |
| **Alarms, events and historical statistics** | "Critical events in the last 24 h? Interface throughput trend for site 100? Worst tunnels by loss?" | `get_monitoring_info` (`events-by-severity`, `approute-tunnels`, ...), `query_statistics` |
| **Active troubleshooting (opt-in)** | "Ping 10.1.1.1 from Branch-1 in VPN 10. Traceroute to the hub." | `run_device_diagnostic` (`VMANAGE_ALLOW_WRITE=true`, `confirm: true`) |
| **Service chaining and service insertion** | "Which service chains are defined? Which VPNs are attached to them? Which policies send traffic to the firewall chain?" | `get_service_insertion`, `get_omp_services`, `run_device_diagnostic` (`service-path`) |
| **Anything else in the API** | "Show IPsec/IKE sessions", "audit log for today" | `search_api_operations` → `describe_api_operation` → `call_api_operation` |
| **Controlled changes (opt-in)** | Any POST/PUT/DELETE operation, only after you approve it | The routing write tools, or `call_api_operation`, with `confirm: true` and `VMANAGE_ALLOW_WRITE=true` |

---

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture/architecture-dark.png">
  <img alt="Architecture of the Cisco Catalyst SD-WAN MCP server: MCP client, MCP server, tool dispatcher, API catalog, template migration, VManageApiService, local caches and the SD-WAN fabric" src="docs/architecture/architecture-light.png">
</picture>

**Interactive version:** [`docs/architecture/architecture.html`](docs/architecture/architecture.html) is a self-contained page with light/dark themes, search, route highlighting, links from every component to its source lines, and SVG/PNG export. GitHub shows its source, so download it or open it from a clone in a browser.

| Component | Source | Role |
|---|---|---|
| **MCP Server** | `src/index.ts`, `src/server.ts` | Loads `.env`, serves MCP over stdio (`ListTools`, `CallTool`). Lists write tools only when `VMANAGE_ALLOW_WRITE=true`, applies the per-call `tenant` option, and trims every reply with `fields`, `filter`, `offset`, `limit` and `count_by`. Preloads the API catalog and device index at startup and logs out of vManage on shutdown. |
| **Tool Dispatcher** | `src/server.ts` (`handleToolCall`) | Resolves device names and runs the dedicated tools. Reads go straight to `VManageApiService`; general API tools and every write go through the API Catalog. |
| **API Catalog** | `src/services/apiCatalog.ts` | Indexes the OpenAPI spec of the connected Manager for `search_api_operations`, `describe_api_operation` and `call_api_operation`. Blocks secret-issuing endpoints, refuses writes unless `VMANAGE_ALLOW_WRITE=true` **and** `confirm: true`, and validates parameters against the spec. |
| **Template Migration** | `src/services/templateMigration.ts` | Runs `deploy_template_migration` one approved step at a time (prepare → deploy → status → deploy_policy_group). Reads through `VManageApiService`; writes go through the API Catalog's write gate. |
| **Config analysis** | `src/services/configReview.ts`, `configVariables.ts`, `configDefects.ts` | In-memory helpers: mask secrets and review what a deploy would change, map template values onto group variables, and detect template-to-group conversion defects. |
| **VManageApiService** | `src/services/vmanageApi.ts` | The only HTTPS client to SD-WAN Manager (undici): JWT or session + XSRF login, tenant `VSessionId`, TLS verify / pin / insecure policy, GET cache and request dedupe, concurrency limit, retries with backoff. |
| **Spec cache** | `~/.cache/catalyst-sdwan-mcp/` | OpenAPI spec per Manager host, reused for 24 h and as a fallback when the Manager is unreachable. |
| **Migration state** | `~/.local/state/cisco-catalyst-sdwan-mcp/` (`VMANAGE_STATE_DIR`) | Per-device migration state (masked running config, no secrets) and a lock shared by all server processes on the machine. |
| **SD-WAN Manager** | REST `/dataservice` | Answers inventory, configuration and statistics itself and proxies real-time queries to WAN edges and controllers. The server never connects to devices directly. |

To regenerate the diagram after a change, edit `docs/architecture/architecture.json` (positions, labels and source line references) and render it again with Archify (`archify finalize architecture docs/architecture/architecture.json docs/architecture/architecture.html --repo-root .`).

---

## Quick start

```bash
# 1. Get the code and build it
git clone https://github.com/waqasdaar/cisco-catalyst-sdwan-mcp.git
cd cisco-catalyst-sdwan-mcp
npm ci && npm run build

# 2. Point it at your Manager
cp .env.example .env && chmod 600 .env
#    edit .env: VMANAGE_HOST, VMANAGE_USERNAME, VMANAGE_PASSWORD

# 3. (Optional) Smoke test with the MCP Inspector
npx @modelcontextprotocol/inspector node build/index.js
```

4. Register the server in your AI client, for example VS Code `.vscode/mcp.json`:

   ```json
   {
     "servers": {
       "catalyst-sdwan": { "type": "stdio", "command": "node", "args": ["${workspaceFolder}/build/index.js"] }
     }
   }
   ```

5. Open the chat in **Agent** mode and ask: *"How many devices are in my SD-WAN fabric?"*

See [Installation](#installation), [Configuration](#configuration) and [Integrating with MCP clients](#integrating-with-mcp-clients) for details and other clients.

---

## Versions and compatibility

| Component | Version | Notes |
|---|---|---|
| MCP server | **1.4.0** | `package.json` version, reported in the MCP `initialize` response |
| Catalyst SD-WAN Manager API | **26.2** | Bundled spec 26.2.1; monitoring and troubleshooting checked against Cisco's [26.2 Monitoring and Troubleshooting API reference](https://developer.cisco.com/docs/sd-wan/26-2/api-reference-monitoring-and-troubleshooting-overview/) (document 26.2.0+2026-07-29) |
| Catalyst SD-WAN Manager (tested) | **Tested on 26.2.1** | Controllers 26.2.1, WAN edges Catalyst 8000V IOS XE 26.02.01. The 1.3.0 monitoring tools were run live with `npm run test:monitoring` (701 read calls; results under [Live tests](#live-tests)) |
| Catalyst SD-WAN Manager (auth) | 20.18.1+ for JWT | Older releases: set `VMANAGE_USE_JWT=false` (session cookie + XSRF token) |
| Node.js | 20.12+ | CI runs the offline tests on Node.js 20, 22 and 24; tested live on Node.js 26 |
| MCP TypeScript SDK | `@modelcontextprotocol/sdk` ^1.0.4 | Tested with 1.27.1 |
| Transport | stdio | The client starts the server as a child process |
| MCP clients tested | OpenChamber 2.5 (bundled OpenCode 2.0.32), OpenCode 1.19 | Other clients use their documented standard MCP config |

### What's new in 1.4.0

Service chaining and service insertion. Existing tools and calls are unchanged.

| Change | Before (1.3.0) | Now (1.4.0) |
|---|---|---|
| Service chain definitions | Only through `call_api_operation` (`serviceChainMapping`) | `get_service_insertion` view `chain-mapping` |
| Service-insertion attachments (UX 2.0) | Not readable: they sit inside service profiles, mixed with all other features | View `attachments`: every service-insertion attachment of the SD-WAN service profiles (also nested under a VPN), with its chain, VPN and services |
| Attachment body schema | – | View `attachment-schema` (`schema_type` post or put) |
| Policies that use a service | Read whole with `list_policy_definitions` and searched by hand | View `policies`: only the sequences of UX 2.0 traffic policies and UX 1.0 data policies whose actions send traffic to a service, service chain or service node group |
| Tool count | 127 read-only / 170 with writes | 128 read-only / 171 with writes (VS Code's limit is 128) |
| Checks | 388 offline checks | 395 offline checks; all four views run live on 26.2.1 |

### What's new in 1.3.0

Dedicated tools for every supported Monitoring, Real-Time Monitoring and Troubleshooting operation of the SD-WAN Manager 26.2 API. Existing tools and calls are unchanged.

| Change | Before (1.2.0) | Now (1.3.0) |
|---|---|---|
| Monitoring and troubleshooting coverage | 112 of the 1,114 operations through dedicated tools; the rest only through `call_api_operation` | 933 through dedicated tools (112 existing + 821 new views); every other operation excluded with a recorded reason ([inventory](#monitoring-and-troubleshooting-inventory)) |
| New read tools | – | `get_device_system_realtime` (81 views, 9 with a synced copy), `get_device_interface_realtime` (84), `get_device_security_realtime` (82), `get_device_dataplane_realtime` (86), `get_monitoring_info` (157), `query_statistics` (36 datasets, up to 7 operations each) |
| New opt-in tool | – | `run_device_diagnostic`: ping, traceroute, nping, tunnel path, service path (needs `VMANAGE_ALLOW_WRITE=true` and `confirm: true`) |
| Existing tools extended | – | `get_bfd_summary` (`view`: 11 more BFD operations, device and fabric-wide), `get_control_summary` (`view`: 4 more control-plane operations). Their default view is unchanged |
| Deprecated APIs | – | Never called: the 51 deprecated operations are not offered, and a view whose operation is deprecated on the connected Manager is refused |
| Tool count | 121 read-only / 163 with writes | 127 read-only / 170 with writes (still under VS Code's 128-tool limit) |
| Concurrency cap | A request slot freed while others waited could be taken by a newcomer, so `VMANAGE_MAX_CONCURRENCY` could be exceeded by one | The freed slot passes straight to the next waiting request; the cap holds exactly (tested with 40 parallel calls) |
| `call_api_operation` | `postEvents` (POST `/event`, an event query) was treated as a write | Treated as the read-only query it is |
| Checks | 354 offline checks | 388 offline checks, plus `npm run verify:monitoring` (every operation accounted for, every view a supported 26.2.1 operation) |

### What's new in 1.2.0

`get_omp_routes` returns complete OMP route tables on large fabrics, and IPv6 OMP routes. Nothing changes for an existing call: without the new argument the answer has the same rows and fields as in 1.1.0, plus two informational keys.

| Change | Before (1.1.0) | Now (1.2.0) |
|---|---|---|
| `vpn_id`, `prefix` | Filtered by the server after the Manager answered. The Manager had already cut the table at about 4,000 rows, so a route beyond the cut could not be found, even by its own prefix | Sent to SD-WAN Manager as the `vpn-id` and `prefix` query parameters (the device narrows the table), and applied again by the server |
| `manager_filter` (new key) | – | `applied`: the Manager applied the filters; `ignored`: it returned rows that do not match (the server still filters them, but a route beyond the cut cannot be read on that release); `none`: no filter asked |
| `manager_row_limit` (new key) | Not reported: a cut table looked complete | Present when an answer has 3,990–4,001 rows, the Manager's real-time limit: `{ limit, families, reason }`. A longer answer shows the limit does not apply on that Manager |
| `family` (new argument) | IPv4 only | `ipv4` (default, unchanged), `ipv6` (reads `/device/omp/routes/{received,advertised}/ompIpv6`), `all` (both tables read in parallel). Rows of `ipv6` and `all` carry `address-family` |
| Offline tests | – | 10 new checks on a simulated Controller with 4,600 paths (above the limit): per-VPN and per-prefix reads past the cut, IPv6, a Manager that ignores the filters |

Clients such as [SD-WAN OMP Lens](https://github.com/waqasdaar/sdwan-omp-lens) use 1.2.0 to read a Controller's table one VPN at a time when the Manager cuts it, and to check it against `get_omp_summary`.

The four general API tools (`list_api_categories`, `search_api_operations`, `describe_api_operation`, `call_api_operation`) download the OpenAPI spec that your vManage publishes at `https://<vmanage>/apidocs/vmanageapi.json`. They therefore follow the API of whatever release you connect to, and new endpoints in later releases are available without code changes.

---

## Supported functionality

### General API tools (full vManage API)

| Tool | Purpose | Key parameters | Example prompt |
|---|---|---|---|
| `list_api_categories` | Lists the API categories (390 on 26.2) with counts of read, write and blocked operations | `filter` | "Which API categories exist for monitoring?" |
| `search_api_operations` | Finds operations by keywords matched against path, operationId, category and summary | `query`, `category`, `method` (`GET`/`POST`/`PUT`/`DELETE`), `access` (`read`/`write`/`blocked`), `limit` (default 25, max 100) | "Find the API for OSPF neighbors." |
| `describe_api_operation` | Shows an operation's documented parameters, request-body schema/example and access level | `operation_id`\* | "What parameters does `createOSPFNeighbors` take?" |
| `call_api_operation` | Calls any operation; parameters and body are validated against the spec | `operation_id`\*, `path_params`, `query`, `body`, `confirm`, `max_items` (default 200), `all_pages` | "Show OSPF neighbors on Branch-1." |

Each of the 4,128 operations in the 26.2 spec falls into one of three access levels:

| Access | Count on 26.2 | Behaviour |
|---|---|---|
| **read** | 2,392 | Runs immediately |
| **write** | 1,672 | Disabled unless `VMANAGE_ALLOW_WRITE=true`; then each call also needs `confirm: true` |
| **blocked** | 64 | Never callable: issues or exposes tokens, passwords, OTPs, credentials or bootstrap configs; file uploads; event streams |

Operations count as **write** when their method is POST, PUT or DELETE, or when their operationId or spec description describes an action. Examples: `setvSmartMtHubList` (pushes the serial list to controllers), `reTriggerNetworkMigration`, telemetry opt-in. vManage has several GET endpoints like these that change state.

### Dedicated tools

Parameters marked `*` are required; all others are optional. Every `device_id` / `device` parameter accepts a **hostname** (e.g. `Branch-1`), **system IP**, UUID or serial number. Real-time device tools query the device through the Manager; tools with `synced` can return the Manager's cached copy instead, which is faster.

**Response shaping (all tools except the API catalog and fabric-wide tools).** Optional arguments trim list results before they reach the assistant, which means fewer tokens and faster answers:

| Argument | Example | Effect |
|---|---|---|
| `fields` | `["host-name", "system-ip", "reachability"]` | Keep only these fields in each row |
| `filter` | `{ "reachability": "unreachable" }` or `{ "color": ["mpls", "private1"] }` | Keep only matching rows (case-insensitive; an array matches any value). The response includes `selection: { matched, of }`. |
| `count_by` | `"reachability"`, `"device-model"`, `"version"` | Return counts per value instead of rows (after `filter`). Summarizes thousands of rows in a few lines. |
| `offset` / `limit` | `0` / `100` | Page through rows (after `filter`). The response includes `page: { offset, returned, total, nextOffset }`. |

Responses stay under 200,000 characters. A larger list is cut at a row boundary and returns `truncated: { returned, total, nextOffset }`; calling again with `offset` set to `nextOffset` continues the list. `list_devices` reads a cached inventory (60 s), which is also preloaded at startup, and returns summary fields unless `fields` or `all_fields: true` is given.

A text answer above the limit (the running configuration of a Controller with a large policy, from `call_api_operation` with `getDeviceRunningConfig`) comes in parts of whole lines: `{ text, sha256, page, truncated }`, with `unit: "characters"`. Call again with `offset` set to `truncated.nextOffset` and join the `text` of every part; `sha256` is the hash of the whole text. The parts are cut from one reading of the device, kept for 60 s. A text within the limit is returned as before.

```json
{ "name": "list_devices", "arguments": { "fields": ["host-name", "system-ip"], "filter": { "device-type": "vedge" } } }
```

#### Fabric-wide (3)

One call answers a fabric-wide question. The server queries every selected WAN edge in parallel and returns a summary plus per-device detail, instead of the assistant calling a per-device tool once per edge. Unreachable edges are listed under `skippedUnreachable` rather than queried, and a device that fails is reported with an `error` without failing the whole call.

Built for large overlays:

- **Bounded fan-out.** A fixed pool of workers (`VMANAGE_FABRIC_CONCURRENCY`, default 6) leaves request slots free for other tools. Real-time sweeps use a smaller pool (`VMANAGE_FABRIC_REALTIME_CONCURRENCY`, default 4) and are capped at 200 edges.
- **Time budget.** A sweep returns within `VMANAGE_FABRIC_DEADLINE_MS` (default 25 s), or `max_wait_seconds` per call. Edges not reached in time are listed under `incomplete`.
- **Resumable.** Per-device results are cached (60 s synced, 15 s real-time), so calling again continues with only the remaining edges.
- **Overload breaker.** After 5 consecutive overload errors (429/5xx/timeouts), the sweep stops instead of adding load to the Manager.
- **Compact output.** Above 50 edges only devices with problems or errors are listed (`detail: "all"` lists every device); summary totals always cover all queried edges.

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_fabric_health` | Overall `status` (`healthy`/`degraded`) with a plain-language `issues` list; Manager deployment (single node or cluster, single- or multi-tenant, provider or tenant view) with node state and services down; a table of every device (system IP, site, reachability, health with CPU/memory, up/total control connections, OMP peers, BFD sessions and TLOCs, problems); fabric totals; active alarms by severity and certificate status | `detail` (`auto`/`all`/`problems`) | "Is my SD-WAN fabric healthy?" |
| `get_fabric_bfd_status` | BFD sessions of every WAN edge: per-device counts, the sessions that are not up, and fabric totals | `site_id`, `devices` (hostnames or system IPs), `synced` | "Are all BFD sessions in the fabric up?" |
| `get_fabric_tlocs` | TLOCs of every WAN edge: color, interface, state and IPs per device, totals per color and TLOCs that are not up | `site_id`, `devices`, `synced` | "How many TLOCs does each branch have, and are any down?" |

`get_fabric_health` takes per-device counters and health from `/health/devices` (falling back to the device inventory), not from the dashboard status widgets, which can report 0 up / 0 down. Unhealthy devices show the cause, e.g. `health red (CPU 96.4%, memory 45.5%)`. The Manager deployment comes from `/clusterManagement/tenancy/mode` and `/clusterManagement/list`; on a multi-tenant Manager in provider view the tenants are listed. Up to 50 devices are all listed; above that only devices with problems (`detail: "all"` lists every device).

The fabric BFD and TLOC tools query devices in real time when 25 or fewer edges are selected, and use vManage's cached (synced) data otherwise; `synced: true` or `false` overrides this. With synced data, results include the time the data was last synced (`syncedDataAsOf`), and edges whose cached BFD sessions are not up are re-checked in real time (`verifiedLive`) before they are reported. vManage processes many real-time device queries slowly, so combine `synced: false` with `site_id` or `devices` on large fabrics.

#### Devices and inventory (5)

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `list_devices` | All fabric devices (Manager, Controllers, Validators, WAN edges) with hostname, type, system IP, site ID, reachability and version | `model` (e.g. `vedge-C8000V`, `vsmart`) | "How many devices are in the SD-WAN fabric?" |
| `get_device_details` | Full inventory record of one device | `device_id`\* | "Show details of Branch-1." |
| `list_reachable_devices` | Devices that are currently reachable | – | "Which devices are reachable right now?" |
| `list_controllers` | Manager, Controller and Validator inventory | – | "List the controllers and their versions." |
| `list_vedge_inventory` | WAN edge authorized list with certificate and validity status | – | "Which WAN edges are in the inventory but not valid?" |

#### Control plane (13)

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_control_connections` | Control connections of a device to Controllers, Validator and Manager | `device_id`\*, `peer_type` (`vedge`/`vsmart`/`vmanage`/`vbond`), `system_ip`, `synced` | "Show Branch-1's control connections to the vSmarts." |
| `get_control_connections_history` | Past connection attempts, errors and down reasons | `device_id`\* | "Why did Branch-2 lose its control connections?" |
| `get_control_local_properties` | System IP, site ID, organization, certificate state, Validator address, max controllers | `device_id`\*, `synced` | "What org name and certificate state does Hub-1 have?" |
| `get_control_wan_interfaces` | Per-TLOC control state: color, interface, public/private IP and port, controller counts | `device_id`\*, `synced` | "How many TLOCs does Branch-1 have?" |
| `get_control_valid_devices` | Authorized device lists held by a Controller (vSmart) | `device_id`\* (controller), `list` (`devices`/`vsmarts`/`vmanage_id`) | "Which edges are authorized on the first Controller?" |
| `get_control_affinity` | Controller-group affinity configuration or status | `device_id`\*, `type` (`config`/`status`) | "Show controller affinity status of Hub-1." |
| `get_control_links` | Fabric-wide control links in a given state | `state`\* (`up`/`down`) | "List all control links that are down." |
| `get_control_status` | Fabric-wide control up/down counts | – | "How many control connections are up vs. down?" |
| `get_control_count` | Control connection counts, fabric-wide or per site | `site_id` | "Control connection count for site 103." |
| `get_control_network_summary` | Per device: control connections, OMP peers, vSmart peers, reachability | `state` (`up`/`down`) | "Give me a fabric-wide control-plane summary." |
| `get_network_connections_summary` | Reachable/unreachable counts per device class | – | "How many WAN edges are unreachable?" |
| `get_control_summary` | Control-plane summary of a device | `device_id`\* | "Control summary of Branch-3." |
| `get_control_statistics` | DTLS control connection statistics | `device_id`\* | "Show DTLS statistics of Branch-1." |

#### OMP – Overlay Management Protocol (9)

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_omp_peers` | OMP peers of a device | `device_id`\*, `synced` | "Show the OMP peers of the first Controller." |
| `get_omp_routes` | OMP routes received or advertised. `vpn_id` and `prefix` are sent to SD-WAN Manager (the device narrows the table) and applied again by the server; `manager_filter` says whether the Manager applied them. SD-WAN Manager returns at most about 4,000 rows of this real-time table: `manager_row_limit` marks an answer that may be cut — read it by `vpn_id` or `prefix` then (1.2.0) | `device_id`\*, `direction` (`received`/`advertised`), `vpn_id`, `prefix`, `family` (`ipv4` default, `ipv6`, `all`) | "Show OMP routes Branch-1 receives in VPN 10." |
| `get_omp_tlocs` | OMP TLOC routes received or advertised | `device_id`\*, `direction`, `color` | "Which TLOCs does Branch-1 advertise?" |
| `get_omp_services` | OMP service routes (VPN, firewall, IDS, ...) | `device_id`\* | "Which OMP services does Hub-1 know?" |
| `get_omp_multicast` | Multicast routes or auto-discovery entries | `device_id`\*, `type` (`routes`/`autodiscover`), `direction` | "Show multicast auto-discovery on Branch-2." |
| `get_omp_cloudx` | Cloud OnRamp (CloudExpress) OMP routes | `device_id`\* | "Any Cloud OnRamp routes on Hub-1?" |
| `get_omp_links` | Fabric-wide OMP peering links in a given state | `state`\* (`up`/`down`) | "List OMP peerings that are down." |
| `get_omp_status` | Fabric-wide OMP up/down counts | – | "Are all OMP peerings up?" |
| `get_omp_summary` | OMP summary of a device | `device_id`\* | "OMP summary of Branch-3." |

##### Large OMP tables: SD-WAN Manager's row limit

SD-WAN Manager answers at most about **4,000 rows** of a real-time OMP route table (`/dataservice/device/omp/routes/received` and `/advertised`). Cisco added this device-side limit in 17.3.5 / 20.3.5 to protect ConfD on the device. The Manager does not say when it cuts. On a Controller every path is a row: with 2 Controllers and 3 transports a prefix has 6 rows, so the limit is reached at about 650 prefixes.

How to read such a table completely with `get_omp_routes`:

1. Read it once. If the answer has `manager_row_limit`, rows beyond the limit may be missing.
2. Read it again one VPN at a time (`vpn_id`), and join the answers. Each VPN comes back whole unless it alone has more than about 4,000 rows. Check that each answer says `manager_filter: "applied"`.
3. For one route, ask for its `prefix`: the device looks it up in its whole table.
4. Compare the number of paths learned from peers with `routes-received` in `get_omp_summary`. Fewer paths means part of the table is still missing (for example, a VPN none of whose paths were in the first answer).

If `manager_filter` is `ignored`, the Manager release does not apply the filters on this endpoint, and a table above the limit cannot be completed through the API. Use the device CLI (`show omp routes`) for the rest.

The server's own response limit (200,000 characters) is separate: a larger answer comes back with `truncated.nextOffset`, and the next page is read with `offset`.

```json
{ "name": "get_omp_routes", "arguments": { "device_id": "vSmart-1", "direction": "received", "vpn_id": "30" } }
```

```json
{ "name": "get_omp_routes", "arguments": { "device_id": "vSmart-1", "family": "all" } }
```

#### Validator – vBond / orchestrator (6)

Use the Validator's system IP or hostname as `device_id`.

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_validator_connections` | Current connections on the Validator, or history | `device_id`\*, `history` | "Show the Validator's connection history." |
| `get_validator_summary` | Validator connection summary | `device_id`\* | "Validator connection summary." |
| `get_validator_statistics` | DTLS/control packet statistics | `device_id`\* | "Show Validator packet statistics." |
| `get_validator_local_properties` | Organization, certificate state, system IP | `device_id`\* | "Which organization name is the Validator using?" |
| `get_validator_valid_devices` | Authorized device lists on the Validator | `device_id`\*, `list` (`vedges`/`vsmarts`/`vmanage_id`) | "How many WAN edges are authorized on the Validator?" |
| `get_validator_proxy_mapping` | NAT/proxy mapping table | `device_id`\* | "Show the Validator NAT mapping table." |

#### Data plane, interfaces, routing and system (9)

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_bfd_sessions` | BFD sessions (tunnels) of a device | `device_id`\*, `synced` | "Are all BFD sessions on Branch-1 up?" |
| `get_bfd_summary` | BFD session summary | `device_id`\* | "BFD summary of Branch-2." |
| `get_bfd_tloc` | BFD session summary per TLOC | `device_id`\* | "BFD sessions per TLOC color on Branch-3." |
| `get_device_tloc` | TLOC information of a device | `device_id`\* | "Show TLOCs of Branch-1." |
| `get_device_vpn` | VPN configuration of a device | `device_id`\* | "Which VPNs are configured on Hub-2?" |
| `get_bridge_table` | Bridge forwarding table | `device_id`\* | "Show the bridge table of Branch-2." |
| `get_device_interfaces` | Interface status and configuration | `device_id`\*, `synced` | "Which interfaces are down on Branch-3?" |
| `get_device_arp` | ARP table (IPv4 to MAC) | `device_id`\* | "Show the ARP table of Hub-1." |
| `get_system_status` | CPU, memory, uptime | `device_id`\*, `synced` | "What's the CPU and memory usage on Hub-1?" |

#### Routing protocols at a glance

Every BGP, OSPF, OSPFv3 and EIGRP operation in the 26.2 spec has a dedicated tool. `npm test` checks this against the spec on every run.

| Area | BGP | OSPF (v2) | OSPFv3 (IPv4 and IPv6) | EIGRP |
|---|---|---|---|---|
| Real-time monitoring | `get_bgp_neighbors`, `get_bgp_routes`, `get_bgp_summary` | `get_ospf_process`, `get_ospf_neighbors`, `get_ospf_interfaces`, `get_ospf_routes`, `get_ospf_database` | `get_ospf_neighbors` / `get_ospf_interfaces` with `version: "ospfv3"` | `get_eigrp_interfaces`, `get_eigrp_routes`, `get_eigrp_topology` |
| UX 2.0 features: read | `get_bgp_config`, `get_bgp_feature_schema` | `get_ospf_config` | `get_ospf_config` with `version: "ospfv3-ipv4"` / `"ospfv3-ipv6"` | `get_eigrp_config` (service profiles) |
| UX 2.0 features: write | `create_bgp_feature`, `associate_bgp_feature`, `update_bgp_feature`, `delete_bgp_feature` | `create_ospf_feature`, `associate_ospf_feature`, `update_ospf_feature`, `delete_ospf_feature` | Same OSPF tools with `version: "ospfv3-ipv4"` / `"ospfv3-ipv6"` | `create_eigrp_feature`, `associate_eigrp_feature`, `update_eigrp_feature`, `delete_eigrp_feature` |
| UX 1.0 templates | `cisco_bgp`, `bgp` | `cisco_ospf`, `ospf` | `cisco_ospfv3` | `eigrp` |
| Spec operations covered | 55 (25 read, 30 write) | 144 including OSPFv3 (63 read, 81 write) | 92 of the 144 (38 read, 54 write) | 23 (11 read, 12 write) |

The UX 1.0 rows use the [routing and multicast template tools](#routing-and-multicast-feature-templates--ux-10-7), which work on all routing and multicast template types.

**RIP and RIPng** have no API in vManage 26.2: no `/device/rip` monitoring, no UX 2.0 routing feature and no UX 1.0 template type. They are configured as IOS XE CLI through [CLI add-ons](#cli-add-ons-rip-ripng-and-other-cli--ux-20-and-ux-10-10).

UX 2.0 configuration tools address a feature by profile, never by raw URL:

- `profile_type` (`service` or `transport`) and `profile` (ID or exact name) pick the feature profile; `solution` picks `sdwan` (default) or `sd-routing`.
- `vpn_feature_id` narrows to the features associated with one VPN feature (SD-WAN: LAN VPN for service, WAN VPN for transport) or VRF feature (SD-Routing). `global_vrf: true` selects the global VRF of an SD-Routing transport profile.
- `feature_id` addresses one feature. All IDs must be UUIDs.

**Typical write workflow** (needs `VMANAGE_ALLOW_WRITE=true`; every write needs `confirm: true` after you approve it):

1. Read the current state: `get_bgp_config` / `get_ospf_config`, and `get_bgp_feature_schema` for the body format.
2. Create the feature in the profile: `create_bgp_feature` / `create_ospf_feature` returns its ID.
3. Attach it to a VPN or VRF: `associate_bgp_feature` / `associate_ospf_feature`.
4. Deploy the configuration group (`preview_config_group_device_config` shows what would change first). Editing a profile never pushes configuration to devices by itself.

To remove a feature, first detach it (`delete_*_feature` with `vpn_feature_id`), then delete it (`delete_*_feature` without `vpn_feature_id`).

#### BGP (9)

The nine tools cover all 55 BGP operations in the 26.2 spec: the 3 real-time monitoring endpoints (with their filters), the 2 feature-schema reads, and the 20 read and 30 write operations for BGP features of SD-WAN and SD-Routing feature profiles. The write tools follow the same rules as the OSPF write tools below.

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_bgp_neighbors` | BGP neighbors | `device_id`\*, `vpn_id`, `peer_addr`, `as` | "Show BGP neighbors on Hub-1 in VPN 10." |
| `get_bgp_routes` | BGP routes | `device_id`\*, `vpn_id`, `prefix`, `nexthop` | "Which BGP routes does Hub-2 have for 10.1.0.0/16?" |
| `get_bgp_summary` | BGP summary | `device_id`\* | "BGP summary of Hub-1." |
| `get_bgp_config` | BGP features of a UX 2.0 service or transport profile, optionally per VPN/VRF feature or one feature | `profile_type`\*, `profile`\*, `solution` (`sdwan`/`sd-routing`), `vpn_feature_id`, `global_vrf`, `feature_id` | "Which BGP features does the Hub-Transport profile have?" |
| `get_bgp_feature_schema` | JSON schema vManage expects for an SD-WAN BGP feature body | `profile_type`\*, `schema_type` (`post` default/`put`) | "What fields does a BGP service feature need?" |
| `create_bgp_feature` | **Write.** Create a BGP feature in a profile; returns its ID | `profile_type`\*, `profile`\*, `body`\*, `confirm`\*, `solution`, `global_vrf` | "Create a BGP AS 65001 feature in Branch-Service." |
| `update_bgp_feature` | **Write.** Replace a feature (full definition); with `vpn_feature_id`, edits its VPN/VRF association | `profile_type`\*, `profile`\*, `feature_id`\*, `body`\*, `confirm`\*, `vpn_feature_id` | "Add a neighbor to the BGP feature in Branch-Service." |
| `delete_bgp_feature` | **Write.** Delete a feature; with `vpn_feature_id`, only removes its association with that VPN/VRF | `profile_type`\*, `profile`\*, `feature_id`\*, `confirm`\*, `vpn_feature_id` | "Detach the BGP feature from VPN 10." |
| `associate_bgp_feature` | **Write.** Attach an existing feature to a VPN feature (sdwan) or VRF feature (sd-routing) | `profile_type`\*, `profile`\*, `vpn_feature_id`\*, `feature_id`\*, `confirm`\*, `global_vrf` | "Attach the BGP feature to the VPN 10 feature." |

#### OSPF and OSPFv3 (10)

The ten tools cover all 144 OSPF operations in the 26.2 spec, 92 of them OSPFv3: the 9 real-time monitoring endpoints, and the 54 read and 81 write operations for OSPF / OSPFv3 features of SD-WAN and SD-Routing feature profiles. OSPFv3 is selected with `version`: `ospfv3` for the monitoring tools, `ospfv3-ipv4` or `ospfv3-ipv6` for the feature tools.

The four write tools change configuration. Like `call_api_operation`, they are disabled unless `VMANAGE_ALLOW_WRITE=true`, each call needs `confirm: true` after you approve it, and the target operation is checked against the Manager's spec before it is sent. Changing a feature in a profile does not deploy it; devices get the change when their configuration group is deployed.

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_ospf_process` | OSPF process details. Can be empty even when OSPF runs in a service VPN; use `get_ospf_interfaces` to confirm OSPF is enabled | `device_id`\* | "Show the OSPF process on Hub-1." |
| `get_ospf_neighbors` | OSPF or OSPFv3 neighbors | `device_id`\*, `version` (`ospfv2` default/`ospfv3`) | "Show OSPF neighbors on Hub-1." |
| `get_ospf_interfaces` | OSPF or OSPFv3 enabled interfaces (with area, VPN, state) | `device_id`\*, `version` | "Is OSPF configured on Branch-2?" |
| `get_ospf_routes` | OSPF routes | `device_id`\* | "Show OSPF routes on Hub-2." |
| `get_ospf_database` | Link-state database | `device_id`\*, `view` (`summary` default/`full`/`external`) | "Show external LSAs on Hub-1." |
| `get_ospf_config` | OSPF / OSPFv3 features of a UX 2.0 service or transport profile, optionally per VPN/VRF feature or one feature | `profile_type`\* (`service`/`transport`), `profile`\*, `solution` (`sdwan`/`sd-routing`), `version` (`ospf`/`ospfv3-ipv4`/`ospfv3-ipv6`), `vpn_feature_id`, `global_vrf`, `feature_id` | "Which OSPF features does the Branch-Service profile have?" |
| `create_ospf_feature` | **Write.** Create an OSPF / OSPFv3 feature in a profile; returns its ID | `profile_type`\*, `profile`\*, `body`\* (`{ name, description, data }`), `confirm`\*, `solution`, `version` | "Create an OSPF area 0 feature in Branch-Service." |
| `update_ospf_feature` | **Write.** Replace a feature (full definition); with `vpn_feature_id`, edits its VPN/VRF association | `profile_type`\*, `profile`\*, `feature_id`\*, `body`\*, `confirm`\*, `vpn_feature_id` | "Change the OSPF hello interval in Branch-Service to 5 s." |
| `delete_ospf_feature` | **Write.** Delete a feature; with `vpn_feature_id`, only removes its association with that VPN/VRF | `profile_type`\*, `profile`\*, `feature_id`\*, `confirm`\*, `vpn_feature_id` | "Detach the OSPF feature from VPN 10 in Branch-Service." |
| `associate_ospf_feature` | **Write.** Attach an existing feature to a VPN feature (sdwan) or VRF feature (sd-routing) | `profile_type`\*, `profile`\*, `vpn_feature_id`\*, `feature_id`\*, `confirm`\*, `global_vrf` | "Attach the OSPF feature to the VPN 10 feature." |

#### EIGRP (8)

The eight tools cover all 23 EIGRP operations in the 26.2 spec: the 3 real-time monitoring endpoints and the 8 read and 12 write operations for EIGRP features. vManage has EIGRP features only in **service** profiles (SD-WAN: profile level and per LAN VPN; SD-Routing: profile level and per VRF), so `profile_type` accepts only `service`. The write tools follow the same rules as the OSPF write tools above.

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_eigrp_interfaces` | EIGRP-enabled interfaces; an empty list means EIGRP is not running | `device_id`\* | "Is EIGRP running on Branch-3?" |
| `get_eigrp_routes` | EIGRP routes | `device_id`\* | "Show EIGRP routes on Branch-3." |
| `get_eigrp_topology` | EIGRP topology table (successors and feasible successors) | `device_id`\* | "Does Branch-3 have a feasible successor for 10.20.0.0/16?" |
| `get_eigrp_config` | EIGRP features of a UX 2.0 service profile, optionally per VPN/VRF feature or one feature | `profile_type`\* (`service`), `profile`\*, `solution` (`sdwan`/`sd-routing`), `vpn_feature_id`, `feature_id` | "Which EIGRP features does the Branch-Service profile have?" |
| `create_eigrp_feature` | **Write.** Create an EIGRP feature in a service profile; returns its ID | `profile_type`\*, `profile`\*, `body`\*, `confirm`\*, `solution` | "Create an EIGRP AS 100 feature in Branch-Service." |
| `update_eigrp_feature` | **Write.** Replace a feature (full definition); with `vpn_feature_id`, edits its VPN/VRF association | `profile_type`\*, `profile`\*, `feature_id`\*, `body`\*, `confirm`\*, `vpn_feature_id` | "Add network 10.30.0.0/16 to the EIGRP feature." |
| `delete_eigrp_feature` | **Write.** Delete a feature; with `vpn_feature_id`, only removes its association with that VPN/VRF | `profile_type`\*, `profile`\*, `feature_id`\*, `confirm`\*, `vpn_feature_id` | "Detach the EIGRP feature from VPN 20." |
| `associate_eigrp_feature` | **Write.** Attach an existing feature to a LAN VPN feature (sdwan) or VRF feature (sd-routing) | `profile_type`\*, `profile`\*, `vpn_feature_id`\*, `feature_id`\*, `confirm`\* | "Attach the EIGRP feature to the VPN 20 feature." |

#### Application-aware routing, flows and statistics (7)

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_app_route_statistics` | AAR tunnel statistics (loss, latency, jitter) | `device_id`\* | "Show tunnel loss and latency on Branch-1." |
| `get_app_route_sla_class` | SLA classes used by application-aware routing | `device_id`\* | "Which SLA classes are configured on Branch-1?" |
| `get_cflowd_flows` | cFlowd flow records | `device_id`\* | "Show cFlowd flows on Branch-3." |
| `get_cflowd_statistics` | cFlowd packet statistics | `device_id`\* | "cFlowd statistics of Branch-3." |
| `get_app_log_flows` | Packet flow logs | `device_id`\* | "Show logged flows on Branch-2." |
| `get_app_log_flow_count` | Number of logged flows | `device_id`\* | "How many flows are being logged on Branch-2?" |
| `get_sdwan_stats` | SD-WAN statistics: ACL drops, data policy, device metrics | `device_id`\* | "Any data-policy drops on Branch-2?" |

#### UX 2.0 configuration (27)

The `solution` parameter selects `sdwan` (default), `sd-routing`, `nfvirtual` or `mobility`. Groups and profiles can be passed by ID or exact name, and devices by hostname, system IP, UUID or chassis number. The dedicated tools cover all 40 configuration-group, policy-group and topology-group operations of the 26.2 spec.

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_ux2_overview` | One-call summary: configuration, policy and topology groups with device counts and deployment state, plus feature-profile counts per type | `solution` | "Are any configuration groups out of sync or failed?" |
| `list_config_groups` | Configuration groups with feature profiles, device counts and deployment state | `solution`, `name` | "How many configuration groups are on vManage?" |
| `get_config_group` | One configuration group with its profiles and associated devices | `config_group`\* | "Which devices does configuration group Branch-CG configure?" |
| `get_config_group_device_variables` | Device-specific variable values (all devices or one) | `config_group`\*, `device` | "Show the variables of Branch-1 in Branch-CG." |
| `preview_config_group_device_config` | **Read-only** preview: configuration the group would push vs. running config, secrets masked. `review` sorts it into settings dropped, changed and added and secrets changed, and lists apart the SIG settings of the policy group of the group's name. Nothing is deployed. | `config_group`\*, `device`\*, `view` (`diff` default/`review`/`new`/`existing`/`both`) | "What would Branch-CG change on Branch-1 if I deployed now?" |
| `plan_config_group_variables` | **Read-only.** For the devices attached to a device template, their values for the configuration group converted from it (and its SIG policy group), from their template values; reports missing and invalid values and template variables no group uses; secret values (passwords, keys, SNMP communities) are masked | `template`\*, `config_group` (default: the template's name) | "Plan the Branch-CG values of the devices on template Branch-CG." |
| `find_config_group_conversion_defects` | **Read-only.** Defects the template-to-group conversion left, against the feature templates: services turned off, NAT lost, SIG settings reset to group defaults, stray tunnel settings; each with its fix | `config_group` (default: all) | "Did the conversion break anything in Branch-CG?" |
| `list_policy_groups` | Policy groups with profiles, device counts and state | `solution` | "List the policy groups." |
| `get_policy_group` | One policy group with profiles and devices | `policy_group`\* | "Which devices use policy group Branch-PG?" |
| `list_topology_groups` | Topology groups (hub-and-spoke, mesh) | `solution` | "Which topology groups exist?" |
| `get_topology_group` | One topology group with its profiles | `topology_group`\* | "Show topology group Hub-Spoke." |
| `list_feature_profiles` | Feature profiles per type (`system`, `transport`, `service`, `cli`, `policy-object`, `application-priority`, ...) | `solution`, `profile_type` | "List all transport profiles." |
| `get_feature_profile` | One profile with its features (parcels) | `profile_type`\*, `profile`\*, `solution` | "Show the features in the Hub-Transport profile." |
| `get_network_hierarchy` | Global, regions, areas and sites. With `node`: one node's details, hierarchy path, device count, parent and children. With `label`: only nodes of that level | `node` (name, hierarchy path such as `Global/EMEA/Paris`, site ID or node ID), `label` (`global`/`region`/`area`/`site`) | "Which sites are under the EMEA region?" |
| `get_hierarchy_cybervision` | Cisco Cyber Vision centers configured in the network settings of the hierarchy, or one center's ID by name | `node` (default Global), `center_name` | "Which Cyber Vision centers are configured?" |
| `create_hierarchy_cybervision` | **Write.** Add or edit Cyber Vision centers in the network settings | `node` (default Global), `body`\* (`{ data: { cvCenterInstances: [...] } }`), `confirm`\* | "Add Cyber Vision center CV-1 at 10.10.10.10." |
| `delete_hierarchy_cybervision` | **Write.** Remove a Cyber Vision center (by ID, or by name, which is looked up) | `node` (default Global), `center_id` or `center_name`, `confirm`\* | "Remove Cyber Vision center CV-1." |
| `get_group_variables` | Device variables of a configuration or policy group: values (all devices or one, optionally with suggestions), the variables schema, or a vManage-side fetch | `group_type`\* (`config`/`policy`), `group`\*, `device`, `schema`, `suggestions`, `fetch_body` | "Which variables does EMEA-Policy-Group need per device?" |
| `get_group_rules` | Automatic device-association rules of a configuration or policy group; bulk rule-association preview of a topology group | `group_type`\* (`config`/`policy`/`topology`), `group`\* | "Which rules add devices to Branch-CG?" |
| `preview_group_device_config` | **Read-only** preview for a policy or topology group: configuration it would push vs. running config. Secrets are masked. Nothing is deployed. | `group_type`\* (`policy`/`topology`), `group`\*, `device`\*, `view` (`diff` default/`review`/`new`/`existing`/`both`) | "What would EMEA-Policy-Group change on EMEA-Paris?" |
| `create_group` | **Write.** Create a configuration, policy or topology group; returns its ID | `group_type`\*, `body`\* (`{ name, description, solution, profiles: [{ id }] }`), `confirm`\* | "Create configuration group Lab-CG with the Lab profiles." |
| `update_group` | **Write.** Replace a group definition (name, description, profiles). Devices change only on deploy. | `group_type`\*, `group`\*, `body`\*, `confirm`\* | "Add the CLI profile to Branch-CG." |
| `delete_group` | **Write.** Delete a group; optionally its feature profiles too (configuration and policy groups) | `group_type`\*, `group`\*, `delete_profiles`, `confirm`\* | "Delete the unused Lab-CG." |
| `associate_group_devices` | **Write.** Add, replace or remove the devices of a configuration or policy group | `group_type`\* (`config`/`policy`), `group`\*, `devices`\*, `mode` (`add` default/`replace`/`remove`), `confirm`\* | "Add Branch-3 to Branch-CG." |
| `update_group_variables` | **Write.** Set device variable values of a configuration or policy group | `group_type`\* (`config`/`policy`), `group`\*, `body`\*, `confirm`\* | "Set the site ID variable of Branch-3 to 300." |
| `deploy_group` | **Write. Pushes configuration to devices.** Deploy a configuration, policy or topology group to the given devices; returns the vManage task | `group_type`\*, `group`\*, `devices`\*, `confirm`\* | "Deploy Branch-CG to Branch-3." |
| `deploy_template_migration` | **Write. Pushes configuration to the device.** Move one device from its device template to the configuration group converted from it, in approved steps: `prepare` (plan the values, detach the template, associate the configuration group and its SIG policy group, set the values, return the review; nothing pushed), `deploy` (push the configuration group; refused without `accept_review` while the review drops or changes settings or changes a password or key, re-salted hashes aside), `status` (control connections and BFD sessions against before), `deploy_policy_group` (push SIG once it configures every SIG setting the device ran before) | `step`\*, `device`\*, `template` (prepare), `config_group`, `accept_review`, `sig_ready`, `wait_seconds`, `confirm`\* | "Migrate Branch-3 from template Branch-CG." |

**Network hierarchy.** The hierarchy tools cover all 4 network-hierarchy operations in the 26.2 spec (the Cyber Vision network settings: 2 reads, 1 create/edit, 1 delete) plus the hierarchy list and node detail (`GET /v1/network-hierarchy[/{id}]`), which vManage serves but does not document. Nodes are found by node ID, hierarchy path, site ID or name; a name used by more than one node is refused with the matching paths. vManage 26.2 accepts network settings only on the **Global** node (other nodes return `NWHAR0005`), so the Cyber Vision tools default to it. The 26.2 API has no operation to create, rename, move or delete regions, areas or sites, so the server cannot change the hierarchy itself; do that in the Manager GUI (**Configuration → Network Hierarchy**).

Recommended change workflow: `get_config_group` / `get_group_variables` → change with `update_group`, `associate_group_devices` or `update_group_variables` → `preview_config_group_device_config` or `preview_group_device_config` for each device → `deploy_group` after you approve the diff.

**Review view.** `view: "review"` sorts what a deploy would change into `dropped` (settings the group does not configure), `changed` (same setting, new value: `console-baud-rate 115200 -> 9600`), `secretsChanged` (passwords, keys and hashes with a new value, masked; type 5/8/9 hashes are marked as possibly only re-salted), `added`, and `defaults` (no action needed), each line with its section (`interface GigabitEthernet2 > ip nat outside`). For a configuration group with a policy group of the same name, where the template-to-group conversion puts SIG, the SIG settings are listed apart in `fromPolicyGroup`. Settings that device templates and configuration groups only write differently are not reported. Review `dropped`, `changed` and `secretsChanged` before deploying.

**Migrating from device templates.** vManage's template-to-group conversion creates the groups but not the devices' values, and on 20.18 it leaves defects. Check the groups first with `find_config_group_conversion_defects` and fix what it reports, then plan the values with `plan_config_group_variables`. Then move one device at a time with `deploy_template_migration`: `prepare` → read the review with the user → `deploy` → `status` until healthy → `deploy_policy_group` for a device with SIG → the next device. Between `deploy` and `deploy_policy_group`, a SIG device has no SIG tunnels: vManage deploys a policy group only on a device that runs its configuration group, and the conversion doesn't carry the SIG provider's credentials, so set them in vManage first (`sig_ready: true` confirms it). Before `deploy`, undo by removing the device from its groups and re-attaching its template. What `prepare` records (the device's running config, masked, and its BFD sessions) is kept in `VMANAGE_STATE_DIR`, so a migration continues after a server restart; without it, `deploy_policy_group` needs `accept_review: true` after the SIG settings are checked by hand. Only one write step runs per device at a time, also across server processes (VS Code and other MCP clients each start one); `status` can follow a running step.

#### Templates and policy – UX 1.0 (7)

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `list_device_templates` | Device (master) templates | `feature` (`all`/`lawful-interception`/`cloud-dock`/`network-design`/`vmanage-default`) | "List the device templates." |
| `list_feature_templates` | Feature templates | – | "How many feature templates exist?" |
| `get_attached_devices` | Devices attached to a device template | `template_id`\* | "Which devices use template X?" |
| `get_template_definition` | Definition of a device or feature template | `template_id`\*, `template_type`\* (`device`/`feature`) | "Show the definition of device template X." |
| `list_policy_lists` | Policy lists (app, color, prefix, site, SLA, TLOC, VPN, ...) | `list_type` | "Show all site lists." |
| `list_policy_definitions` | Policy definitions of one type | `definition_type`\* (`acl`, `approute`, `control`, `data`, `hubandspoke`, `mesh`, `qosmap`, `zonebasedfw`, ...) | "List the app-route policy definitions." |
| `list_policies` | Centralized (vSmart), localized (vEdge) and security policies | `policy_type` (`vsmart`/`vedge`/`security`) | "Which centralized policy is active?" |

#### Routing and multicast feature templates – UX 1.0 (7)

These tools only act on the routing and multicast template types: `cisco_bgp`, `cisco_ospf`, `cisco_ospfv3`, `eigrp`, `cedge_igmp`, `cedge_pim`, `cedge_multicast` (IOS XE) and `bgp`, `ospf`, `igmp`, `pim`, `multicast` (vEdge); other templates are refused. The write tools follow the same rules as the UX 2.0 write tools. Changing a template does not reconfigure devices until their device templates are pushed again, and vManage refuses to delete a template that a device template still uses.

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `list_routing_templates` | Routing and multicast feature templates with attached device counts | `protocol` (`all` default/`bgp`/`ospf`/`ospfv3`/`eigrp`/`igmp`/`pim`/`multicast`) | "Which OSPF feature templates exist?" |
| `get_routing_template` | One template's definition and the device templates using it | `template_id`\* | "Show the BGP-Hub template and where it is used." |
| `get_routing_template_schema` | Field definition of a routing template type | `template_type`\*, `version` (default `15.0.0`) | "What fields does a Cisco OSPFv3 template have?" |
| `create_routing_template` | **Write.** Create a routing feature template | `body`\* (`templateName`, `templateDescription`, `templateType`, `deviceType`, `templateMinVersion`, `templateDefinition`, `factoryDefault`), `confirm`\* | "Create a Cisco BGP template for AS 65001." |
| `update_routing_template` | **Write.** Replace a routing template (type cannot change) | `template_id`\*, `body`\*, `confirm`\* | "Change the hello interval in the OSPF-Branch template." |
| `delete_routing_template` | **Write.** Delete a routing template | `template_id`\*, `confirm`\* | "Delete the unused BGP-Lab template." |
| `clone_routing_template` | **Write.** Copy a routing template under a new name; returns the new ID (not attached anywhere) | `template_id`\*, `name`\*, `description`, `confirm`\* | "Copy the BGP-Hub template as BGP-Hub-Lab." |

#### Multicast: IGMP, PIM, overlay multicast, MFIB (10)

The ten tools cover all 26 multicast operations in the 26.2 spec: 15 real-time monitoring endpoints (grouped by `view`), the multicast feature schema, and the 4 read and 6 write operations for multicast features. vManage has UX 2.0 multicast features only in **SD-WAN service** profiles (profile level and per LAN VPN), so `profile_type` accepts only `service` and `solution` only `sdwan`. UX 1.0 IGMP, PIM and multicast templates use the [routing and multicast template tools](#routing-and-multicast-feature-templates--ux-10-7). OMP multicast routes stay in `get_omp_multicast`. The write tools follow the same rules as the OSPF write tools.

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_igmp_status` | IGMP joined groups, interfaces, statistics or summary | `device_id`\*, `view` (`groups` default/`interface`/`statistics`/`summary`) | "Which multicast groups have receivers behind Branch-1?" |
| `get_pim_status` | PIM neighbors, interfaces, RP mappings or statistics | `device_id`\*, `view` (`neighbor` default/`interface`/`rp-mapping`/`statistics`) | "Which RP does Branch-1 use for 239.1.1.1?" |
| `get_multicast_status` | SD-WAN overlay multicast: topology, RPF, replicators or PIM tunnels | `device_id`\*, `view` (`topology` default/`rpf`/`replicator`/`tunnel`) | "Which replicator does Branch-2 use?" |
| `get_mfib` | Multicast forwarding (MFIB): summary, outgoing interface lists or statistics | `device_id`\*, `view` (`summary` default/`oil`/`stats`) | "Is multicast traffic being forwarded on Hub-1?" |
| `get_multicast_config` | Multicast features of a UX 2.0 service profile, optionally per LAN VPN feature or one feature | `profile_type`\* (`service`), `profile`\*, `vpn_feature_id`, `feature_id` | "Which multicast settings does Branch-Service configure?" |
| `get_multicast_feature_schema` | JSON schema vManage expects for a multicast feature body | `schema_type` (`post` default/`put`) | "What fields does a multicast feature have?" |
| `create_multicast_feature` | **Write.** Create a multicast feature in a service profile; returns its ID | `profile_type`\*, `profile`\*, `body`\*, `confirm`\* | "Create a multicast feature with a static RP of 10.1.1.1." |
| `update_multicast_feature` | **Write.** Replace a feature (full definition); with `vpn_feature_id`, edits its LAN VPN association | `profile_type`\*, `profile`\*, `feature_id`\*, `body`\*, `confirm`\*, `vpn_feature_id` | "Enable SPT-only in the multicast feature." |
| `delete_multicast_feature` | **Write.** Delete a feature; with `vpn_feature_id`, only removes its association with that LAN VPN | `profile_type`\*, `profile`\*, `feature_id`\*, `confirm`\*, `vpn_feature_id` | "Detach the multicast feature from VPN 10." |
| `associate_multicast_feature` | **Write.** Attach an existing feature to a LAN VPN feature | `profile_type`\*, `profile`\*, `vpn_feature_id`\*, `feature_id`\*, `confirm`\* | "Attach the multicast feature to the VPN 10 feature." |

#### IPv6: monitoring, policy objects, trackers (11)

The eleven tools cover all 83 IPv6 operations in the 26.2 spec apart from OSPFv3 (which the [OSPF tools](#ospf-and-ospfv3-10) cover): 15 real-time monitoring endpoints, 36 UX 1.0 IPv6 policy-object operations (IPv6 prefix lists, data IPv6 prefix lists, IPv6 ACL and IPv6 device-access definitions) and 32 UX 2.0 IPv6 tracker and tracker-group operations (SD-WAN transport profiles and WAN Ethernet/cellular interfaces). The write tools follow the same rules as the other write tools.

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_ipv6_status` | IPv6 state by `view`: `nd` (default), `neighbors`, `routes`, `fib`, `interface-stats`, `dhcpv6`, `nat64`, `omp-received`, `omp-advertised`, `cflowd-flows` | `device_id`\*, `view`, `vpn_id`, `prefix`, `protocol`, `if_name`, `mac`, `tloc`, `color`, `src_addr`, `dst_addr`, `app` (each view accepts the filters it supports) | "Which IPv6 routes does Branch-1 learn over OMP in VPN 10?" |
| `get_ipv6_policy_status` | IPv6 ACL names, associations, counters, policers; SGACL IPv6 counters and permissions | `device_id`\*, `view` | "Are IPv6 ACL counters increasing on Hub-1?" |
| `get_ipv6_policy_object` | UX 1.0 IPv6 prefix lists, data IPv6 prefix lists, `aclv6` and `deviceaccesspolicyv6` definitions; list, one object, by info tag, or a read-only CLI preview | `kind`\*, `object_id`, `info_tag`, `preview`, `preview_body` | "Show the IPv6 ACLs and the CLI they render to." |
| `create_ipv6_policy_object` | **Write.** Create an IPv6 list or definition | `kind`\*, `body`\*, `confirm`\* | "Create an IPv6 prefix list with 2001:db8:10::/48." |
| `update_ipv6_policy_object` | **Write.** Replace a list or definition; `mode: multiple` or `bulk` for definitions | `kind`\*, `object_id`, `mode`, `body`\*, `confirm`\* | "Add a sequence to the IPv6 ACL." |
| `delete_ipv6_policy_object` | **Write.** Delete by ID, or every prefix list with an info tag | `kind`\*, `object_id` or `info_tag`, `confirm`\* | "Delete the lab IPv6 prefix lists." |
| `get_ipv6_tracker` | IPv6 trackers or tracker groups of a transport profile or one WAN interface, or their body schema | `profile`, `tracker_type` (`tracker`/`group`), `vpn_feature_id`, `interface_type` (`ethernet`/`cellular`), `interface_feature_id`, `tracker_id`, `schema_type` | "Which IPv6 trackers does the Transport profile use?" |
| `create_ipv6_tracker` | **Write.** Create an IPv6 tracker or tracker group | `profile`\*, `tracker_type`, `body`\*, `confirm`\* | "Create an IPv6 tracker probing 2001:db8::1." |
| `associate_ipv6_tracker` | **Write.** Attach a tracker to a WAN Ethernet or cellular interface feature | `profile`\*, `vpn_feature_id`\*, `interface_type`\*, `interface_feature_id`\*, `tracker_id`\*, `confirm`\* | "Attach the IPv6 tracker to GigabitEthernet1." |
| `update_ipv6_tracker` | **Write.** Replace a tracker; with the interface scope, edits its association | `profile`\*, `tracker_id`\*, `body`\*, `confirm`\* | "Change the IPv6 tracker interval to 30 s." |
| `delete_ipv6_tracker` | **Write.** Delete a tracker; with the interface scope, only detaches it | `profile`\*, `tracker_id`\*, `confirm`\* | "Detach the IPv6 tracker from the cellular interface." |

For IPv6 routes use `view: "routes"`: it works on every platform. IOS XE edges reject the `fib` view (`/device/ip/v6fib` is answered only by vEdge and controllers), and their `/device/ip/routetable` is empty, so `routes` reads the IETF routing list and keeps only IPv6 entries (`prefix` and `protocol` are matched by the server).

#### CLI add-ons: RIP, RIPng and other CLI – UX 2.0 and UX 1.0 (10)

CLI add-ons carry raw IOS XE configuration that is appended to a device's configuration. They are how protocols without a vManage API, such as **RIP** (`router rip`) and **RIPng** (`ipv6 router rip`), are configured. UX 2.0 keeps them as `config` features in CLI feature profiles (SD-WAN and SD-Routing; all 10 operations covered); UX 1.0 as `cli-template` feature templates.

The write tools follow the same rules as the other write tools (`VMANAGE_ALLOW_WRITE=true`, `confirm: true`, validated against the spec). Update tools change only the fields you give and keep the rest. Devices get the change when their configuration group is deployed (UX 2.0) or their device template is pushed again (UX 1.0). vManage does not check the CLI text until then, so preview it with `preview_config_group_device_config` first.

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `list_cli_addons` | CLI add-on features of all CLI profiles or one, with their configuration text | `profile`, `solution` (`sdwan`/`sd-routing`), `contains` | "Which CLI add-ons configure RIP?" (`contains: "router rip"`) |
| `get_cli_addon` | One CLI add-on feature | `profile`\*, `feature_id`\*, `solution` | "Show the add-on CLI of the Branch CLI profile." |
| `create_cli_addon` | **Write.** Add a CLI add-on feature to a CLI profile | `profile`\*, `name`\*, `config`\*, `description`, `solution`, `confirm`\* | "Add RIPng on the LAN to the Branch CLI profile." |
| `update_cli_addon` | **Write.** Change a CLI add-on feature (omitted fields unchanged; `config` replaces the whole text) | `profile`\*, `feature_id`\*, `name`, `description`, `config`, `confirm`\* | "Add network 10.20.0.0 to the RIP add-on." |
| `delete_cli_addon` | **Write.** Delete a CLI add-on feature | `profile`\*, `feature_id`\*, `confirm`\* | "Remove the RIP add-on from the Branch CLI profile." |
| `list_cli_templates` | UX 1.0 CLI add-on templates (`cli-template`) | `contains` (reads each template) | "Which CLI templates contain ipv6 router rip?" |
| `get_cli_template` | One CLI template: configuration text and the device templates using it | `template_id`\* | "Show the RIP-CLI template and where it is used." |
| `create_cli_template` | **Write.** Create a CLI add-on template | `name`\*, `config`\*, `device_types`\* (e.g. `["vedge-C8000V"]`), `description`, `min_version`, `confirm`\* | "Create a CLI template with RIP version 2 for C8000V." |
| `update_cli_template` | **Write.** Change a CLI template (type and device models kept) | `template_id`\*, `name`, `description`, `config`, `confirm`\* | "Replace the config of the RIP-CLI template." |
| `delete_cli_template` | **Write.** Delete a CLI template | `template_id`\*, `confirm`\* | "Delete the unused RIP-CLI template." |

#### Cloud OnRamp, administration and applications (8)

| Tool | Description | Key parameters | Example prompt |
|---|---|---|---|
| `get_cloudx_status` | Cloud OnRamp for SaaS: sites per application | – | "Cloud OnRamp status for Office 365." |
| `get_cloudx_gateway_list` | Cloud OnRamp gateway sites | – | "Which sites are Cloud OnRamp gateways?" |
| `get_cloudx_client_list` | Cloud OnRamp client sites | – | "Which sites are Cloud OnRamp clients?" |
| `get_cloudx_apps` | Cloud OnRamp applications and VPNs | – | "Which SaaS apps are enabled for Cloud OnRamp?" |
| `list_alarms` | Active alarms | `limit` (default 100), `site_id` | "Any active alarms for site 103?" |
| `get_certificate_summary` | Certificate validity summary | – | "Are any certificates about to expire?" |
| `get_cluster_status` | Manager cluster health per node | – | "Is the vManage cluster healthy?" |
| `list_custom_apps` | Custom application definitions | – | "List the custom applications." |

Anything else in the API, such as the audit log, software images or certificates management, is available through `search_api_operations` and `call_api_operation`.

#### Service chaining and service insertion (1)

The SD-WAN Manager 26.2 API documents one service-chaining read, `GET /v1/service-insertion/service-chain-mapping`, and one action, the service path trace (`POST /device/tools/servicepath/{deviceIP}`). Service-insertion attachments are features (parcels) of UX 2.0 service profiles, and service chaining is applied by traffic and data policy actions, so `get_service_insertion` reads those documented profile and policy endpoints and keeps only the service-insertion parts.

| View | What it returns | Endpoints | Key parameters | Example prompt |
|---|---|---|---|---|
| `chain-mapping` (default) | Service chain definitions with their name and number | `GET /v1/service-insertion/service-chain-mapping` | – | "Which service chains are defined?" |
| `attachments` | Every service-insertion attachment of the SD-WAN service profiles, also when nested under a LAN VPN: profile, parcel ID, name, and its data (service chain definition and instance, VPN, services) | `GET /v1/feature-profile/sdwan/service[/{id}]?details=true` (one request per profile) | `profile` (ID or name) | "Which VPNs of Hub-Service are attached to a service chain?" |
| `attachment-schema` | JSON schema of an attachment body. Served by 26.2.1 but not in its published spec | `GET /v1/feature-profile/sdwan/service/service-insertion-attachment/schema` | `schema_type` (`post`, `put`) | "What fields does a service-insertion attachment have?" |
| `policies` | The sequences of UX 2.0 traffic policies and UX 1.0 data policies whose actions send traffic to a service, service chain or service node group, with their match and service actions | `GET /v1/feature-profile/sdwan/application-priority[/{id}]?details=true`, `GET /template/policy/definition/data[/{id}]` | `profile` (application-priority profile; then UX 1.0 policies are skipped) | "Which policies send traffic to the firewall chain?" |

Related tools: `get_omp_services` (service routes such as FW, IDS or netsvc advertised in OMP), `get_device_dataplane_realtime` views `endpoint-trackers` and `fib` (service reachability), `get_device_security_realtime` view `policy-data-filter` (policy counters on the device), and `run_device_diagnostic` view `service-path` (opt-in) to trace the service path of a flow.

Not available: creating or changing service chains and attachments. The 26.2 spec documents no write operation for them, and the server only sends writes that are in the Manager's spec. Use the Manager GUI (**Configuration → Service Insertion**), then read the result with `get_service_insertion`.

#### Monitoring and troubleshooting: SD-WAN Manager 26.2 (7)

These tools cover the [Monitoring and Troubleshooting](https://developer.cisco.com/docs/sd-wan/26-2/api-reference-monitoring-and-troubleshooting-overview/) section of the SD-WAN Manager 26.2 API: Monitoring, Real-Time Monitoring and Troubleshooting. Cisco's 26.2 reference (document 26.2.0+2026-07-29) has 1,094 operations, all present in the bundled 26.2.1 spec, which adds 20 more (GNSS, LTE450, raw socket, file-based data collection): 1,114 in all.

One tool per operation would mean more than 900 tools, far past the 128 tools VS Code accepts. Each tool therefore groups an area's operations under `view`: one view is one API operation (method and endpoint), with its own parameters. Omit `view` and the tool lists its views with endpoint, summary, device handling and parameters (required ones end in `*`).

| Tool | Views | What it covers | Key parameters | Example prompt |
|---|---:|---|---|---|
| `get_device_system_realtime` | 81 (+9 synced) | System info, clock, CPU and memory, hardware inventory/environment/alarms/errors, software and SMUs, reboot history, crash logs, licences, NTP, power, SFP diagnostics, GNSS, geofencing, ignition, feature list, commit list, AAA servers and users, logging, PKI trustpoints, insecure configuration, NFVIS/CSP and VMs, virtual applications, netstat/ss/nslookup, on-demand status | `view`, `device_id`, `synced`, `query`, `path_params` | "Did Branch-1 crash or reboot this week?" |
| `get_device_interface_realtime` | 84 | Interface, error, queue, QoS, port, packet-size and ARP statistics, serial, TrustSec and VPN interfaces, LACP, switchport, VLAN, VRRP, PPP and PPPoE, DHCP client/server, 802.1X, bridge, transport connections, cellular, EIOLTE, LTE450, VDSL, WLAN and wireless, CFM, raw sockets, voice | `view`, `device_id`, `query` | "Which interfaces on Branch-2 have input errors?" |
| `get_device_security_realtime` | 82 | IPsec and IKE SAs and sessions (including pairwise keys), IPv4 ACL names/associations/counters/policers, data and app-route policy filters, QoS map/scheduler, policy from the Controller, identity bindings and pxGrid, ZBFW and zone pairs, policer, UTD, Umbrella, DNS defense, NGFW, SSL proxy, SIG and SSE tunnels, TrustSec, security device health and advisories, firewall/IPS/URL-F per device | `view`, `device_id`, `query`, `body` | "Are the IKE sessions on Hub-1 up?" |
| `get_device_dataplane_realtime` | 86 | Tunnel, BFD, IPsec, FEC, GRE keepalive and packet-duplication statistics, FIB and route table, NAT, per-tunnel QoS, QFP resources and drops, SD-WAN drop statistics, AppQoE, DRE, TCP optimisation and proxy, DPI, cflowd collectors/templates and FNF, app hosting, Cloud OnRamp gateway and local exits, endpoint and static-route trackers | `view`, `device_id`, `query`, `body` | "Show FEC recovery per tunnel on Branch-1." |
| `get_monitoring_info` | 157 | Alarms (queries, counts, severity, top N, fields, notification rules, underlay), events (queries, severity, components, types), device and hardware health, device status and counters, TLOC utilisation, CDP/LLDP neighbours, boot-up time, device state and statistics data, approute tunnel/transport summaries, device/tunnel/site/application health, QFP drop, temperature, interface, DPI, QoS, SDRA, power, crypto VPN, EIOLTE and network-availability summaries, statistics processing status and bulk-download Managers, search, server info, device bring-up and control-connection troubleshooting, admin-tech lists, file-based data-collection status, NWPI task/trace history, log sessions, device groups | `view`, `device_id`, `query`, `path_params`, `body` | "Critical events at site 100 in the last 24 hours?" |
| `query_statistics` | 36 datasets | The statistics API of SD-WAN Manager: `apphosting`, `apphostinginterface`, `approute`, `approute-fec`, `art`, `bridgeinterface`, `bridgemac`, `cloudx`, `dpi`, `dpi-agg-app`, `dpi-packet-dup`, `dpi-recovery`, `eiolte`, `endpointTracker`, `flowlog`, `fwall`, `interface`, `ipsalert`, `nwa`, `perfmon`, `powerconsumption`, `ppl-ctg`, `ppl-reordering`, `qfp`, `qfpdrop`, `qos`, `sitehealth`, `speedtest`, `sul-connections`, `system`, `temperature`, `tunnel-health`, `umbrella`, `urlf`, `vnfstatistics`, `wlanclientinfo`. Operations: `fields`, `query-fields`, `raw`, `aggregation`, `app-aggregation`, `doccount`, `page` | `dataset`\*, `operation`, `body`, `query`, `all_pages` | "Average interface throughput per site, last hour." |
| `run_device_diagnostic` | 5 | **Opt-in.** Ping, traceroute, nping, tunnel path and service path from a device, through SD-WAN Manager | `view`\*, `device_id`\*, `body`\*, `confirm`\* | "Ping 10.1.1.1 from Branch-1 in VPN 10." |

Two existing tools gained views. Their default view is unchanged:

| Tool | New views |
|---|---|
| `get_bfd_summary` | Device: `device-summary`, `device-state`, `device-tloc-state`, `tloc-interface-map`, `history`. Fabric-wide (no `device_id`): `links`, `status`, `sites-summary`, `sites-detail`, `remote-sites`, `tloc-detail` |
| `get_control_summary` | `device-summary`, `connections-info`, `region-connections`, `wan-interface-color` |

**Parameters.**

- `device_id` takes a hostname, system IP, UUID or serial number. The server fills the operation's device parameter with it: `deviceId`, `deviceIp` and `deviceIP` get the system IP, `deviceUUID` and `uuid` get the UUID. A fabric-wide view refuses `device_id`; a device view without it is refused before any request.
- `query` carries the other query parameters by their API name (for example `{"vpn-id": "10"}`, `{"ifname": "GigabitEthernet1"}`, `{"query": "{...}"}`). Names, required parameters, types and enums are checked against the Manager's own spec; an unknown name is refused with the list of allowed ones.
- `path_params` fills path parameters that do not identify the device, for example `{"type": "loss_percentage"}` for `approute-tunnels` or `{"alarm_uuid": "..."}` for `alarm`.
- `body` is the request of the POST views (`*-query`, `alarms-top-n`, `events-by-uuids`, `admin-techs-on-device`, the diagnostics) and of `query_statistics`. It is the vManage query document, for example `{"query": {"condition": "AND", "rules": [{"value": ["24"], "field": "entry_time", "type": "date", "operator": "last_n_hours"}]}}`.
- `synced: true` reads the Manager's cached copy instead of the device, for the 9 system views that have one (hardware inventory, environment and alarms, software, SMUs, reboot history, crash logs, feature list, NFVIS pNICs).
- Every view returns rows that `fields`, `filter`, `count_by`, `offset` and `limit` can shape, like the other list tools.

**Examples.**

```json
{ "tool": "get_device_interface_realtime", "arguments": { "view": "interface-errors", "device_id": "Branch-2", "query": { "vpn-id": "0" } } }
{ "tool": "get_device_system_realtime", "arguments": { "view": "reboot-history", "device_id": "Branch-1", "synced": true } }
{ "tool": "get_device_security_realtime", "arguments": { "view": "ipsec-ike-sessions", "device_id": "Hub-1", "fields": ["remote-tloc-address", "state"] } }
{ "tool": "get_device_dataplane_realtime", "arguments": { "view": "tunnel-statistics", "device_id": "Branch-1", "count_by": "dest-ip" } }
{ "tool": "get_monitoring_info", "arguments": { "view": "events-by-severity", "query": { "severity-level": "critical", "site-id": "100" } } }
{ "tool": "get_monitoring_info", "arguments": { "view": "approute-tunnels", "path_params": { "type": "loss_percentage" }, "query": { "limit": 10 } } }
{ "tool": "get_bfd_summary", "arguments": { "view": "sites-summary", "query": { "vpnId": "0" } } }
{ "tool": "query_statistics", "arguments": { "dataset": "interface", "operation": "aggregation", "body": { "query": { "condition": "AND", "rules": [{ "value": ["1"], "field": "entry_time", "type": "date", "operator": "last_n_hours" }] }, "aggregation": { "field": [{ "property": "interface", "sequence": 1 }], "metrics": [{ "property": "tx_kbps", "type": "avg" }] } } } }
{ "tool": "run_device_diagnostic", "arguments": { "view": "ping", "device_id": "Branch-1", "body": { "host": "10.1.1.1", "vpn": "10", "count": "5" }, "confirm": true } }
```

**How a view runs.** The view names an operation (method and path template) in the 26.2 spec. At call time the server looks the operation up in the spec published by the connected Manager and refuses it, before sending anything, when the Manager does not have it, when it is deprecated there, or when its access level does not match the tool (a read tool never runs an operation classified as state-changing). Parameters are then validated by the API catalog and the request goes through the shared client: pooled keep-alive connections, one shared login, the `VMANAGE_MAX_CONCURRENCY` cap, combining of identical concurrent requests, retries with jittered backoff for GETs on 429/502/503/504 and dropped connections (not on other errors, timeouts or POSTs), and the real-time (`VMANAGE_TIMEOUT_MS`) or list (`VMANAGE_LIST_TIMEOUT_MS`) timeout. Real-time answers are never cached, so they are always current.

**Large answers.** A device table is returned whole to the server, which keeps the reply under 200,000 characters: a larger answer is cut at a row boundary with `truncated.nextOffset`. Continue with `offset`, or reduce it with `filter`, `fields`, `count_by`, or the API's own filters in `query` (sent to the device, which is cheaper). Statistics `page` operations follow `scrollId` with `all_pages: true` (up to 50 pages).

**Deliberately not implemented.** 181 operations of the three categories have no view, each for a recorded reason:

- **Deprecated (51).** Marked deprecated in the 26.2 spec: the `bfd`, `cflowd`, `device` and `system/stats` statistics families, SecureX tokens, `/device/config/html`, `/device/dpi/qosmos/applications` and the UMTS statistics. Cisco names no replacement in the spec; the inventory lists the closest supported tool or view.
- **State-changing (84).** They start, stop or change something: admin-tech generation, copy and deletion, factory reset, interface and user reset, port-hop color change, alarm and notification-rule settings, statistics collection and queue settings, packet capture, debug log, speed test and NWPI sessions, MRE workflows, CLI analysis. `call_api_operation` runs them when `VMANAGE_ALLOW_WRITE=true` and `confirm: true`.
- **Files, secrets and session data (46).** CSV exports of JSON operations and file downloads, device running configurations and interface running config (they can hold passwords and keys; `preview_config_group_device_config` returns a masked running configuration), reads of a streaming troubleshooting session that only a state-changing operation can start, one GET that runs statistics processing, one token-path download and one file upload.

##### Monitoring and troubleshooting inventory

Every operation of the three categories, with the tool and view that implements it or the reason it has none.

<!-- monitoring-inventory:start -->
Generated by `npm run verify:monitoring -- --write` from the bundled SD-WAN Manager 2.0.0 spec (26.2.1).

| Item | Count |
|---|---|
| Monitoring, Real-Time Monitoring and Troubleshooting operations | 1114 |
| Supported (not deprecated) | 1063 |
| Implemented by the 1.3.0 monitoring tools and views | 821 |
| Already served by earlier dedicated tools | 112 |
| Excluded: deprecated | 51 |
| Excluded: state-changing | 84 |
| Excluded: excluded read | 44 |
| Excluded: unsupported over mcp | 2 |

<details><summary>Implemented operations (tool and view per endpoint)</summary>

| Category | Method | Endpoint | Tool | View |
|---|---|---|---|---|
| File based RealTime Data Collection - Get Data Collection status for a Request UUID | GET | `/dataservice/device/file-based/data-collection/status/{requestUUID}` | `get_monitoring_info` | `data-collection-status` |
| File based RealTime Data Collection - Get Data Collection status for Device UUID | GET | `/dataservice/device/file-based/data-collection/all-statuses/{deviceUUID}` | `get_monitoring_info` | `data-collection-statuses` |
| File based RealTime Data Collection - Get Supported Commands List for a Device UUID | GET | `/dataservice/device/file-based/data-collection/supported-commands/{deviceUUID}` | `get_monitoring_info` | `data-collection-commands` |
| Monitoring: Alarms Details | POST | `/dataservice/alarms` | `get_monitoring_info` | `alarms-query` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/aggregation` | `get_monitoring_info` | `alarms-aggregation` |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/aggregation` | `get_monitoring_info` | `alarms-aggregation-query` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/count` | `get_monitoring_info` | `alarms-count` |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/count` | `get_monitoring_info` | `alarms-count-query` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/disabled` | `get_monitoring_info` | `alarms-disabled` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/doccount` | `get_monitoring_info` | `alarms-doccount` |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/doccount` | `get_monitoring_info` | `alarms-doccount-query` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/fields` | `get_monitoring_info` | `alarm-fields` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/link-state-alarm` | `get_monitoring_info` | `alarm-link-state-config` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/master` | `get_monitoring_info` | `alarms-leader` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/notviewed` | `get_monitoring_info` | `alarms-not-viewed` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/page` | `get_monitoring_info` | `alarms-page` |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/page` | `get_monitoring_info` | `alarms-page-query` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/purgefrequency` | `get_monitoring_info` | `alarms-purge-frequency` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/query/fields` | `get_monitoring_info` | `alarm-query-fields` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/query/input` | `get_monitoring_info` | `alarm-query-input` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/rulenamedisplay/keyvalue` | `get_monitoring_info` | `alarm-types` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/severity` | `get_monitoring_info` | `alarms-by-severity` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/severity/summary` | `get_monitoring_info` | `alarms-severity-summary` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/severitymappings` | `get_monitoring_info` | `alarm-severity-mappings` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/stats` | `get_monitoring_info` | `alarms-stats` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/topic` | `get_monitoring_info` | `alarm-topic` |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/topn` | `get_monitoring_info` | `alarms-top-n` |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/uuid/{alarm_uuid}` | `get_monitoring_info` | `alarm` |
| Monitoring: Alarms Notification | GET | `/dataservice/notifications/rules` | `get_monitoring_info` | `alarm-notification-rules` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphosting` | `query_statistics` | `apphosting / raw` |
| Monitoring: App Hosting | POST | `/dataservice/statistics/apphosting` | `query_statistics` | `apphosting / raw` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphosting/aggregation` | `query_statistics` | `apphosting / aggregation` |
| Monitoring: App Hosting | POST | `/dataservice/statistics/apphosting/aggregation` | `query_statistics` | `apphosting / aggregation` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphosting/doccount` | `query_statistics` | `apphosting / doccount` |
| Monitoring: App Hosting | POST | `/dataservice/statistics/apphosting/doccount` | `query_statistics` | `apphosting / doccount` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphosting/fields` | `query_statistics` | `apphosting / fields` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphosting/page` | `query_statistics` | `apphosting / page` |
| Monitoring: App Hosting | POST | `/dataservice/statistics/apphosting/page` | `query_statistics` | `apphosting / page` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphosting/query/fields` | `query_statistics` | `apphosting / query-fields` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphostinginterface` | `query_statistics` | `apphostinginterface / raw` |
| Monitoring: App Hosting | POST | `/dataservice/statistics/apphostinginterface` | `query_statistics` | `apphostinginterface / raw` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphostinginterface/aggregation` | `query_statistics` | `apphostinginterface / aggregation` |
| Monitoring: App Hosting | POST | `/dataservice/statistics/apphostinginterface/aggregation` | `query_statistics` | `apphostinginterface / aggregation` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphostinginterface/doccount` | `query_statistics` | `apphostinginterface / doccount` |
| Monitoring: App Hosting | POST | `/dataservice/statistics/apphostinginterface/doccount` | `query_statistics` | `apphostinginterface / doccount` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphostinginterface/fields` | `query_statistics` | `apphostinginterface / fields` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphostinginterface/page` | `query_statistics` | `apphostinginterface / page` |
| Monitoring: App Hosting | POST | `/dataservice/statistics/apphostinginterface/page` | `query_statistics` | `apphostinginterface / page` |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphostinginterface/query/fields` | `query_statistics` | `apphostinginterface / query-fields` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute` | `query_statistics` | `approute / raw` |
| Monitoring: Application Aware Routing | POST | `/dataservice/statistics/approute` | `query_statistics` | `approute / raw` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/aggregation` | `query_statistics` | `approute / aggregation` |
| Monitoring: Application Aware Routing | POST | `/dataservice/statistics/approute/aggregation` | `query_statistics` | `approute / aggregation` |
| Monitoring: Application Aware Routing | POST | `/dataservice/statistics/approute/app-agg/aggregation` | `query_statistics` | `approute / app-aggregation` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/device/tunnel/summary` | `get_monitoring_info` | `approute-device-tunnel-summary` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/device/tunnels` | `get_monitoring_info` | `approute-device-tunnels` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/doccount` | `query_statistics` | `approute / doccount` |
| Monitoring: Application Aware Routing | POST | `/dataservice/statistics/approute/doccount` | `query_statistics` | `approute / doccount` |
| Monitoring: Application Aware Routing | POST | `/dataservice/statistics/approute/fec/aggregation` | `query_statistics` | `approute-fec / aggregation` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/fields` | `query_statistics` | `approute / fields` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/page` | `query_statistics` | `approute / page` |
| Monitoring: Application Aware Routing | POST | `/dataservice/statistics/approute/page` | `query_statistics` | `approute / page` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/query/fields` | `query_statistics` | `approute / query-fields` |
| Monitoring: Application Aware Routing | POST | `/dataservice/statistics/approute/tloc` | `get_monitoring_info` | `approute-tloc` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/transport/{type}` | `get_monitoring_info` | `approute-transport` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/transport/summary/{type}` | `get_monitoring_info` | `approute-transport-summary` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/tunnel/{type}/summary` | `get_monitoring_info` | `approute-tunnel-summary` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/tunnels/{type}` | `get_monitoring_info` | `approute-tunnels` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/tunnels/health/{type}` | `get_monitoring_info` | `approute-tunnels-health` |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/tunnels/summary/{type}` | `get_monitoring_info` | `approute-tunnels-summary` |
| Monitoring: ART | GET | `/dataservice/statistics/art` | `query_statistics` | `art / raw` |
| Monitoring: ART | POST | `/dataservice/statistics/art` | `query_statistics` | `art / raw` |
| Monitoring: ART | GET | `/dataservice/statistics/art/aggregation` | `query_statistics` | `art / aggregation` |
| Monitoring: ART | POST | `/dataservice/statistics/art/aggregation` | `query_statistics` | `art / aggregation` |
| Monitoring: ART | GET | `/dataservice/statistics/art/doccount` | `query_statistics` | `art / doccount` |
| Monitoring: ART | POST | `/dataservice/statistics/art/doccount` | `query_statistics` | `art / doccount` |
| Monitoring: ART | GET | `/dataservice/statistics/art/fields` | `query_statistics` | `art / fields` |
| Monitoring: ART | GET | `/dataservice/statistics/art/page` | `query_statistics` | `art / page` |
| Monitoring: ART | POST | `/dataservice/statistics/art/page` | `query_statistics` | `art / page` |
| Monitoring: ART | GET | `/dataservice/statistics/art/query/fields` | `query_statistics` | `art / query-fields` |
| Monitoring: BootUp Time | GET | `/dataservice/device/bootup/time` | `get_monitoring_info` | `bootup-time` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgeinterface` | `query_statistics` | `bridgeinterface / raw` |
| Monitoring: Bridge | POST | `/dataservice/statistics/bridgeinterface` | `query_statistics` | `bridgeinterface / raw` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgeinterface/aggregation` | `query_statistics` | `bridgeinterface / aggregation` |
| Monitoring: Bridge | POST | `/dataservice/statistics/bridgeinterface/aggregation` | `query_statistics` | `bridgeinterface / aggregation` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgeinterface/doccount` | `query_statistics` | `bridgeinterface / doccount` |
| Monitoring: Bridge | POST | `/dataservice/statistics/bridgeinterface/doccount` | `query_statistics` | `bridgeinterface / doccount` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgeinterface/fields` | `query_statistics` | `bridgeinterface / fields` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgeinterface/page` | `query_statistics` | `bridgeinterface / page` |
| Monitoring: Bridge | POST | `/dataservice/statistics/bridgeinterface/page` | `query_statistics` | `bridgeinterface / page` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgeinterface/query/fields` | `query_statistics` | `bridgeinterface / query-fields` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgemac` | `query_statistics` | `bridgemac / raw` |
| Monitoring: Bridge | POST | `/dataservice/statistics/bridgemac` | `query_statistics` | `bridgemac / raw` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgemac/aggregation` | `query_statistics` | `bridgemac / aggregation` |
| Monitoring: Bridge | POST | `/dataservice/statistics/bridgemac/aggregation` | `query_statistics` | `bridgemac / aggregation` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgemac/doccount` | `query_statistics` | `bridgemac / doccount` |
| Monitoring: Bridge | POST | `/dataservice/statistics/bridgemac/doccount` | `query_statistics` | `bridgemac / doccount` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgemac/fields` | `query_statistics` | `bridgemac / fields` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgemac/page` | `query_statistics` | `bridgemac / page` |
| Monitoring: Bridge | POST | `/dataservice/statistics/bridgemac/page` | `query_statistics` | `bridgemac / page` |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgemac/query/fields` | `query_statistics` | `bridgemac / query-fields` |
| Monitoring: CDP | GET | `/dataservice/device/cdp/neighbors` | `get_monitoring_info` | `cdp-neighbors` |
| Monitoring: Cedge Cflowd | GET | `/dataservice/device/cedgecflowd/app-fwd-cflowd-flows` | `get_device_dataplane_realtime` | `cedge-cflowd-flows` |
| Monitoring: Cedge Cflowd | GET | `/dataservice/device/redundancy-group/app-group` | `get_device_dataplane_realtime` | `redundancy-group-apps` |
| Monitoring: Cellular-EIOLTE | GET | `/dataservice/statistics/eiolte` | `query_statistics` | `eiolte / raw` |
| Monitoring: Cellular-EIOLTE | POST | `/dataservice/statistics/eiolte` | `query_statistics` | `eiolte / raw` |
| Monitoring: Cellular-EIOLTE | GET | `/dataservice/statistics/eiolte/aggregation` | `query_statistics` | `eiolte / aggregation` |
| Monitoring: Cellular-EIOLTE | POST | `/dataservice/statistics/eiolte/aggregation` | `query_statistics` | `eiolte / aggregation` |
| Monitoring: Cellular-EIOLTE | POST | `/dataservice/statistics/eiolte/cellularAggregation` | `get_monitoring_info` | `eiolte-cellular-query` |
| Monitoring: Cellular-EIOLTE | GET | `/dataservice/statistics/eiolte/doccount` | `query_statistics` | `eiolte / doccount` |
| Monitoring: Cellular-EIOLTE | POST | `/dataservice/statistics/eiolte/doccount` | `query_statistics` | `eiolte / doccount` |
| Monitoring: Cellular-EIOLTE | GET | `/dataservice/statistics/eiolte/fields` | `query_statistics` | `eiolte / fields` |
| Monitoring: Cellular-EIOLTE | GET | `/dataservice/statistics/eiolte/page` | `query_statistics` | `eiolte / page` |
| Monitoring: Cellular-EIOLTE | POST | `/dataservice/statistics/eiolte/page` | `query_statistics` | `eiolte / page` |
| Monitoring: Cellular-EIOLTE | GET | `/dataservice/statistics/eiolte/query/fields` | `query_statistics` | `eiolte / query-fields` |
| Monitoring: Cellular-EIOLTE | POST | `/dataservice/statistics/eiolte/uniqueAggregation` | `get_monitoring_info` | `eiolte-unique-query` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/application/fields` | `get_device_dataplane_realtime` | `cflowd-application-fields` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/collector` | `get_device_dataplane_realtime` | `cflowd-collectors` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/device/fields` | `get_device_dataplane_realtime` | `cflowd-device-fields` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/flows-count` | `get_device_dataplane_realtime` | `cflowd-flow-count` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/fnf/cache-stats` | `get_device_dataplane_realtime` | `fnf-cache-stats` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/fnf/export-client-stats` | `get_device_dataplane_realtime` | `fnf-export-client-stats` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/fnf/export-stats` | `get_device_dataplane_realtime` | `fnf-export-stats` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/fnf/flow-monitor` | `get_device_dataplane_realtime` | `fnf-flow-monitor` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/fnf/monitor-stats` | `get_device_dataplane_realtime` | `fnf-monitor-stats` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/template` | `get_device_dataplane_realtime` | `cflowd-template` |
| Monitoring: CloudExpress | GET | `/dataservice/statistics/cloudx` | `query_statistics` | `cloudx / raw` |
| Monitoring: CloudExpress | POST | `/dataservice/statistics/cloudx` | `query_statistics` | `cloudx / raw` |
| Monitoring: CloudExpress | GET | `/dataservice/statistics/cloudx/aggregation` | `query_statistics` | `cloudx / aggregation` |
| Monitoring: CloudExpress | POST | `/dataservice/statistics/cloudx/aggregation` | `query_statistics` | `cloudx / aggregation` |
| Monitoring: CloudExpress | GET | `/dataservice/statistics/cloudx/doccount` | `query_statistics` | `cloudx / doccount` |
| Monitoring: CloudExpress | POST | `/dataservice/statistics/cloudx/doccount` | `query_statistics` | `cloudx / doccount` |
| Monitoring: CloudExpress | GET | `/dataservice/statistics/cloudx/fields` | `query_statistics` | `cloudx / fields` |
| Monitoring: CloudExpress | GET | `/dataservice/statistics/cloudx/page` | `query_statistics` | `cloudx / page` |
| Monitoring: CloudExpress | POST | `/dataservice/statistics/cloudx/page` | `query_statistics` | `cloudx / page` |
| Monitoring: CloudExpress | GET | `/dataservice/statistics/cloudx/query/fields` | `query_statistics` | `cloudx / query-fields` |
| Monitoring: Crypto VPN | POST | `/dataservice/statistics/cryptovpn/common` | `get_monitoring_info` | `cryptovpn-query` |
| Monitoring: Crypto VPN | POST | `/dataservice/statistics/cryptovpn/dmvpn` | `get_monitoring_info` | `cryptovpn-dmvpn-query` |
| Monitoring: Device Configuration Security Advisories | GET | `/dataservice/advisories/insecure-config/devices` | `get_device_security_realtime` | `advisories-devices` |
| Monitoring: Device Configuration Security Advisories | GET | `/dataservice/advisories/insecure-config/devices/{deviceIP}` | `get_device_security_realtime` | `advisories-device` |
| Monitoring: Device Configuration Security Advisories | GET | `/dataservice/advisories/insecure-config/summary` | `get_device_security_realtime` | `advisories-summary` |
| Monitoring: Device Details | GET | `/dataservice/data/device/state/{state_data_type}` | `get_monitoring_info` | `device-state-data` |
| Monitoring: Device Details | GET | `/dataservice/data/device/state/{state_data_type}/fields` | `get_monitoring_info` | `device-state-fields` |
| Monitoring: Device Details | GET | `/dataservice/data/device/state/{state_data_type}/query` | `get_monitoring_info` | `device-state-query` |
| Monitoring: Device Details | GET | `/dataservice/device/counters` | `get_monitoring_info` | `device-counters` |
| Monitoring: Device Details | GET | `/dataservice/device/devicestatus` | `get_monitoring_info` | `device-only-status` |
| Monitoring: Device Details | GET | `/dataservice/device/featuresupport` | `get_monitoring_info` | `device-feature-support` |
| Monitoring: Device Details | GET | `/dataservice/device/hardwarehealth/detail` | `get_monitoring_info` | `hardware-health-detail` |
| Monitoring: Device Details | GET | `/dataservice/device/hardwarehealth/summary` | `get_monitoring_info` | `hardware-health-summary` |
| Monitoring: Device Details | GET | `/dataservice/device/keyvalue` | `get_monitoring_info` | `device-key-values` |
| Monitoring: Device Details | GET | `/dataservice/device/models` | `get_monitoring_info` | `device-models` |
| Monitoring: Device Details | GET | `/dataservice/device/models/{uuid}` | `get_monitoring_info` | `device-model` |
| Monitoring: Device Details | GET | `/dataservice/device/monitor` | `get_monitoring_info` | `device-monitor` |
| Monitoring: Device Details | GET | `/dataservice/device/queues` | `get_monitoring_info` | `sync-queues` |
| Monitoring: Device Details | GET | `/dataservice/device/stats` | `get_monitoring_info` | `stats-queues` |
| Monitoring: Device Details | GET | `/dataservice/device/status` | `get_monitoring_info` | `device-status` |
| Monitoring: Device Details | GET | `/dataservice/device/sync_status` | `get_monitoring_info` | `syncing-devices` |
| Monitoring: Device Details | GET | `/dataservice/device/tier` | `get_monitoring_info` | `device-tiers` |
| Monitoring: Device Details | GET | `/dataservice/device/tlocutil` | `get_monitoring_info` | `tloc-utilization` |
| Monitoring: Device Details | GET | `/dataservice/device/tlocutil/detail` | `get_monitoring_info` | `tloc-utilization-detail` |
| Monitoring: Device Details | GET | `/dataservice/device/unconfigured` | `get_monitoring_info` | `unconfigured-devices` |
| Monitoring: Device Details | GET | `/dataservice/device/unreachable` | `get_monitoring_info` | `unreachable-devices` |
| Monitoring: Device Details | GET | `/dataservice/device/vedgeinventory/summary` | `get_monitoring_info` | `vedge-inventory-summary` |
| Monitoring: Device Details | GET | `/dataservice/device/vmanage` | `get_monitoring_info` | `manager-system-ip` |
| Monitoring: Device Health | GET | `/dataservice/statistics/devicehealth/history` | `get_monitoring_info` | `device-health-history` |
| Monitoring: Device Health | GET | `/dataservice/statistics/devicehealth/overview/{type}` | `get_monitoring_info` | `device-health-overview` |
| Monitoring: Device Statistics Details | GET | `/dataservice/data/device/statistics` | `get_monitoring_info` | `device-statistics-types` |
| Monitoring: Device Statistics Details | GET | `/dataservice/data/device/statistics/{state_data_type}` | `get_monitoring_info` | `device-statistics` |
| Monitoring: Device Statistics Details | GET | `/dataservice/data/device/statistics/{state_data_type}/doccount` | `get_monitoring_info` | `device-statistics-doccount` |
| Monitoring: Device Statistics Details | GET | `/dataservice/data/device/statistics/{state_data_type}/fields` | `get_monitoring_info` | `device-statistics-fields` |
| Monitoring: Device Statistics Details | GET | `/dataservice/data/device/statistics/alarm/active` | `get_monitoring_info` | `device-active-alarms` |
| Monitoring: Device Statistics Details V2 | GET | `/dataservice/v2/data/device/statistics/interfacestatistics` | `get_monitoring_info` | `interface-statistics-v2` |
| Monitoring: Device Statistics Details V2 | GET | `/dataservice/v2/data/device/statistics/interfacestatistics/doccount` | `get_monitoring_info` | `interface-statistics-v2-doccount` |
| Monitoring: Device Statistics Details V2 | GET | `/dataservice/v2/data/device/statistics/interfacestatistics/fields` | `get_monitoring_info` | `interface-statistics-v2-fields` |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi` | `query_statistics` | `dpi / raw` |
| Monitoring: DPI | POST | `/dataservice/statistics/dpi` | `query_statistics` | `dpi / raw` |
| Monitoring: DPI | POST | `/dataservice/statistics/dpi/agg-app/aggregation` | `query_statistics` | `dpi-agg-app / aggregation` |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi/aggregation` | `query_statistics` | `dpi / aggregation` |
| Monitoring: DPI | POST | `/dataservice/statistics/dpi/aggregation` | `query_statistics` | `dpi / aggregation` |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi/applications` | `get_monitoring_info` | `dpi-top-applications` |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi/applications/summary` | `get_monitoring_info` | `dpi-applications-summary` |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi/device/application/flowcount` | `get_monitoring_info` | `dpi-application-flow-count` |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi/device/applications` | `get_monitoring_info` | `dpi-device-applications` |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi/device/details/applications` | `get_monitoring_info` | `dpi-device-application-details` |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi/doccount` | `query_statistics` | `dpi / doccount` |
| Monitoring: DPI | POST | `/dataservice/statistics/dpi/doccount` | `query_statistics` | `dpi / doccount` |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi/fields` | `query_statistics` | `dpi / fields` |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi/page` | `query_statistics` | `dpi / page` |
| Monitoring: DPI | POST | `/dataservice/statistics/dpi/page` | `query_statistics` | `dpi / page` |
| Monitoring: DPI | POST | `/dataservice/statistics/dpi/pktdup/aggregation` | `query_statistics` | `dpi-packet-dup / aggregation` |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi/query/fields` | `query_statistics` | `dpi / query-fields` |
| Monitoring: DPI | POST | `/dataservice/statistics/dpi/recovery/aggregation` | `query_statistics` | `dpi-recovery / aggregation` |
| Monitoring: DPI - On-demand troubleshooting | GET | `/dataservice/statistics/on-demand/queue` | `get_monitoring_info` | `stats-on-demand-queue` |
| Monitoring: DPI - On-demand troubleshooting | GET | `/dataservice/statistics/on-demand/queue/properties` | `get_monitoring_info` | `stats-on-demand-properties` |
| Monitoring: Endpoint Tracker Status | GET | `/dataservice/statistics/endpointTracker` | `query_statistics` | `endpointTracker / raw` |
| Monitoring: Endpoint Tracker Status | POST | `/dataservice/statistics/endpointTracker` | `query_statistics` | `endpointTracker / raw` |
| Monitoring: Endpoint Tracker Status | GET | `/dataservice/statistics/endpointTracker/aggregation` | `query_statistics` | `endpointTracker / aggregation` |
| Monitoring: Endpoint Tracker Status | POST | `/dataservice/statistics/endpointTracker/aggregation` | `query_statistics` | `endpointTracker / aggregation` |
| Monitoring: Endpoint Tracker Status | GET | `/dataservice/statistics/endpointTracker/doccount` | `query_statistics` | `endpointTracker / doccount` |
| Monitoring: Endpoint Tracker Status | POST | `/dataservice/statistics/endpointTracker/doccount` | `query_statistics` | `endpointTracker / doccount` |
| Monitoring: Endpoint Tracker Status | GET | `/dataservice/statistics/endpointTracker/fields` | `query_statistics` | `endpointTracker / fields` |
| Monitoring: Endpoint Tracker Status | GET | `/dataservice/statistics/endpointTracker/page` | `query_statistics` | `endpointTracker / page` |
| Monitoring: Endpoint Tracker Status | POST | `/dataservice/statistics/endpointTracker/page` | `query_statistics` | `endpointTracker / page` |
| Monitoring: Endpoint Tracker Status | GET | `/dataservice/statistics/endpointTracker/query/fields` | `query_statistics` | `endpointTracker / query-fields` |
| Monitoring: Events | GET | `/dataservice/event` | `get_monitoring_info` | `events` |
| Monitoring: Events | POST | `/dataservice/event` | `get_monitoring_info` | `events-query` |
| Monitoring: Events | GET | `/dataservice/event/aggregation` | `get_monitoring_info` | `events-aggregation` |
| Monitoring: Events | POST | `/dataservice/event/aggregation` | `get_monitoring_info` | `events-aggregation-query` |
| Monitoring: Events | POST | `/dataservice/event/byuuids` | `get_monitoring_info` | `events-by-uuids` |
| Monitoring: Events | GET | `/dataservice/event/component/keyvalue` | `get_monitoring_info` | `event-components` |
| Monitoring: Events | GET | `/dataservice/event/doccount` | `get_monitoring_info` | `events-doccount` |
| Monitoring: Events | POST | `/dataservice/event/doccount` | `get_monitoring_info` | `events-doccount-query` |
| Monitoring: Events | GET | `/dataservice/event/getEventsByComponent` | `get_monitoring_info` | `event-names-by-component` |
| Monitoring: Events | GET | `/dataservice/event/listeners` | `get_monitoring_info` | `event-listeners` |
| Monitoring: Events | GET | `/dataservice/event/page` | `get_monitoring_info` | `events-page` |
| Monitoring: Events | POST | `/dataservice/event/page` | `get_monitoring_info` | `events-page-query` |
| Monitoring: Events | GET | `/dataservice/event/query/fields` | `get_monitoring_info` | `event-query-fields` |
| Monitoring: Events | GET | `/dataservice/event/query/input` | `get_monitoring_info` | `event-query-input` |
| Monitoring: Events | GET | `/dataservice/event/severity` | `get_monitoring_info` | `events-by-severity` |
| Monitoring: Events | GET | `/dataservice/event/severity/summary` | `get_monitoring_info` | `events-severity-summary` |
| Monitoring: Events | GET | `/dataservice/event/types/keyvalue` | `get_monitoring_info` | `event-types` |
| Monitoring: Flowlog | GET | `/dataservice/statistics/flowlog` | `query_statistics` | `flowlog / raw` |
| Monitoring: Flowlog | POST | `/dataservice/statistics/flowlog` | `query_statistics` | `flowlog / raw` |
| Monitoring: Flowlog | GET | `/dataservice/statistics/flowlog/aggregation` | `query_statistics` | `flowlog / aggregation` |
| Monitoring: Flowlog | POST | `/dataservice/statistics/flowlog/aggregation` | `query_statistics` | `flowlog / aggregation` |
| Monitoring: Flowlog | GET | `/dataservice/statistics/flowlog/doccount` | `query_statistics` | `flowlog / doccount` |
| Monitoring: Flowlog | POST | `/dataservice/statistics/flowlog/doccount` | `query_statistics` | `flowlog / doccount` |
| Monitoring: Flowlog | GET | `/dataservice/statistics/flowlog/fields` | `query_statistics` | `flowlog / fields` |
| Monitoring: Flowlog | GET | `/dataservice/statistics/flowlog/page` | `query_statistics` | `flowlog / page` |
| Monitoring: Flowlog | POST | `/dataservice/statistics/flowlog/page` | `query_statistics` | `flowlog / page` |
| Monitoring: Flowlog | GET | `/dataservice/statistics/flowlog/query/fields` | `query_statistics` | `flowlog / query-fields` |
| Monitoring: Health | GET | `/dataservice/health/devices/overview` | `get_monitoring_info` | `devices-health-overview` |
| Monitoring: Interface Statistics | GET | `/dataservice/statistics/interface` | `query_statistics` | `interface / raw` |
| Monitoring: Interface Statistics | POST | `/dataservice/statistics/interface` | `query_statistics` | `interface / raw` |
| Monitoring: Interface Statistics | GET | `/dataservice/statistics/interface/aggregation` | `query_statistics` | `interface / aggregation` |
| Monitoring: Interface Statistics | POST | `/dataservice/statistics/interface/aggregation` | `query_statistics` | `interface / aggregation` |
| Monitoring: Interface Statistics | POST | `/dataservice/statistics/interface/app-agg/aggregation` | `query_statistics` | `interface / app-aggregation` |
| Monitoring: Interface Statistics | GET | `/dataservice/statistics/interface/ccapacity/distribution` | `get_monitoring_info` | `interface-capacity` |
| Monitoring: Interface Statistics | GET | `/dataservice/statistics/interface/doccount` | `query_statistics` | `interface / doccount` |
| Monitoring: Interface Statistics | POST | `/dataservice/statistics/interface/doccount` | `query_statistics` | `interface / doccount` |
| Monitoring: Interface Statistics | GET | `/dataservice/statistics/interface/fields` | `query_statistics` | `interface / fields` |
| Monitoring: Interface Statistics | GET | `/dataservice/statistics/interface/page` | `query_statistics` | `interface / page` |
| Monitoring: Interface Statistics | POST | `/dataservice/statistics/interface/page` | `query_statistics` | `interface / page` |
| Monitoring: Interface Statistics | GET | `/dataservice/statistics/interface/query/fields` | `query_statistics` | `interface / query-fields` |
| Monitoring: Interface Statistics | GET | `/dataservice/statistics/interface/type` | `get_monitoring_info` | `interface-types` |
| Monitoring: IPsAlert | GET | `/dataservice/statistics/ipsalert` | `query_statistics` | `ipsalert / raw` |
| Monitoring: IPsAlert | POST | `/dataservice/statistics/ipsalert` | `query_statistics` | `ipsalert / raw` |
| Monitoring: IPsAlert | GET | `/dataservice/statistics/ipsalert/aggregation` | `query_statistics` | `ipsalert / aggregation` |
| Monitoring: IPsAlert | POST | `/dataservice/statistics/ipsalert/aggregation` | `query_statistics` | `ipsalert / aggregation` |
| Monitoring: IPsAlert | GET | `/dataservice/statistics/ipsalert/doccount` | `query_statistics` | `ipsalert / doccount` |
| Monitoring: IPsAlert | POST | `/dataservice/statistics/ipsalert/doccount` | `query_statistics` | `ipsalert / doccount` |
| Monitoring: IPsAlert | GET | `/dataservice/statistics/ipsalert/fields` | `query_statistics` | `ipsalert / fields` |
| Monitoring: IPsAlert | GET | `/dataservice/statistics/ipsalert/page` | `query_statistics` | `ipsalert / page` |
| Monitoring: IPsAlert | POST | `/dataservice/statistics/ipsalert/page` | `query_statistics` | `ipsalert / page` |
| Monitoring: IPsAlert | GET | `/dataservice/statistics/ipsalert/query/fields` | `query_statistics` | `ipsalert / query-fields` |
| Monitoring: LLDP | GET | `/dataservice/device/lldp/neighbors` | `get_monitoring_info` | `lldp-neighbors` |
| Monitoring: Network Availability | POST | `/dataservice/statistics/nwa` | `query_statistics` | `nwa / raw` |
| Monitoring: Network Availability | POST | `/dataservice/statistics/nwa/aggregation` | `query_statistics` | `nwa / aggregation` |
| Monitoring: Network Availability | POST | `/dataservice/statistics/nwa/details` | `get_monitoring_info` | `network-availability-query` |
| Monitoring: Performance Monitor | POST | `/dataservice/statistics/perfmon/aggregation` | `query_statistics` | `perfmon / aggregation` |
| Monitoring: Performance Monitor | GET | `/dataservice/statistics/perfmon/application/heatmap/detail` | `get_monitoring_info` | `app-health-heatmap` |
| Monitoring: Performance Monitor | POST | `/dataservice/statistics/perfmon/application/site/health` | `get_monitoring_info` | `app-health-site-query` |
| Monitoring: Performance Monitor | GET | `/dataservice/statistics/perfmon/application/sites/health` | `get_monitoring_info` | `app-health-by-site` |
| Monitoring: Performance Monitor | GET | `/dataservice/statistics/perfmon/applications/site/health` | `get_monitoring_info` | `app-health-site` |
| Monitoring: Performance Monitor | GET | `/dataservice/statistics/perfmon/applications/sites/health` | `get_monitoring_info` | `app-health-sites` |
| Monitoring: Power Consumption Statistics | POST | `/dataservice/statistics/powerconsumption` | `query_statistics` | `powerconsumption / raw` |
| Monitoring: Power Consumption Statistics | POST | `/dataservice/statistics/powerconsumption/aggregation` | `query_statistics` | `powerconsumption / aggregation` |
| Monitoring: Power Consumption Statistics | POST | `/dataservice/statistics/powerconsumption/device` | `get_monitoring_info` | `power-device-query` |
| Monitoring: Power Consumption Statistics | POST | `/dataservice/statistics/powerconsumption/energymix` | `get_monitoring_info` | `power-energy-mix-query` |
| Monitoring: Power Consumption Statistics | GET | `/dataservice/statistics/powerconsumption/supportdevicelist` | `get_monitoring_info` | `power-devices` |
| Monitoring: Power Consumption Statistics | POST | `/dataservice/statistics/powerconsumption/total` | `get_monitoring_info` | `power-total-query` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/ctg` | `query_statistics` | `ppl-ctg / raw` |
| Monitoring: PPL | POST | `/dataservice/statistics/ppl/ctg` | `query_statistics` | `ppl-ctg / raw` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/ctg/aggregation` | `query_statistics` | `ppl-ctg / aggregation` |
| Monitoring: PPL | POST | `/dataservice/statistics/ppl/ctg/aggregation` | `query_statistics` | `ppl-ctg / aggregation` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/ctg/doccount` | `query_statistics` | `ppl-ctg / doccount` |
| Monitoring: PPL | POST | `/dataservice/statistics/ppl/ctg/doccount` | `query_statistics` | `ppl-ctg / doccount` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/ctg/fields` | `query_statistics` | `ppl-ctg / fields` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/ctg/page` | `query_statistics` | `ppl-ctg / page` |
| Monitoring: PPL | POST | `/dataservice/statistics/ppl/ctg/page` | `query_statistics` | `ppl-ctg / page` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/ctg/query/fields` | `query_statistics` | `ppl-ctg / query-fields` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/reordering` | `query_statistics` | `ppl-reordering / raw` |
| Monitoring: PPL | POST | `/dataservice/statistics/ppl/reordering` | `query_statistics` | `ppl-reordering / raw` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/reordering/aggregation` | `query_statistics` | `ppl-reordering / aggregation` |
| Monitoring: PPL | POST | `/dataservice/statistics/ppl/reordering/aggregation` | `query_statistics` | `ppl-reordering / aggregation` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/reordering/doccount` | `query_statistics` | `ppl-reordering / doccount` |
| Monitoring: PPL | POST | `/dataservice/statistics/ppl/reordering/doccount` | `query_statistics` | `ppl-reordering / doccount` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/reordering/fields` | `query_statistics` | `ppl-reordering / fields` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/reordering/page` | `query_statistics` | `ppl-reordering / page` |
| Monitoring: PPL | POST | `/dataservice/statistics/ppl/reordering/page` | `query_statistics` | `ppl-reordering / page` |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/reordering/query/fields` | `query_statistics` | `ppl-reordering / query-fields` |
| Monitoring: Qfp | GET | `/dataservice/statistics/qfp` | `query_statistics` | `qfp / raw` |
| Monitoring: Qfp | POST | `/dataservice/statistics/qfp` | `query_statistics` | `qfp / raw` |
| Monitoring: Qfp | GET | `/dataservice/statistics/qfp/aggregation` | `query_statistics` | `qfp / aggregation` |
| Monitoring: Qfp | POST | `/dataservice/statistics/qfp/aggregation` | `query_statistics` | `qfp / aggregation` |
| Monitoring: Qfp | GET | `/dataservice/statistics/qfp/doccount` | `query_statistics` | `qfp / doccount` |
| Monitoring: Qfp | POST | `/dataservice/statistics/qfp/doccount` | `query_statistics` | `qfp / doccount` |
| Monitoring: Qfp | GET | `/dataservice/statistics/qfp/fields` | `query_statistics` | `qfp / fields` |
| Monitoring: Qfp | GET | `/dataservice/statistics/qfp/page` | `query_statistics` | `qfp / page` |
| Monitoring: Qfp | POST | `/dataservice/statistics/qfp/page` | `query_statistics` | `qfp / page` |
| Monitoring: Qfp | GET | `/dataservice/statistics/qfp/query/fields` | `query_statistics` | `qfp / query-fields` |
| Monitoring: Qfp Drop Statistics | GET | `/dataservice/statistics/qfpdrop` | `query_statistics` | `qfpdrop / raw` |
| Monitoring: Qfp Drop Statistics | POST | `/dataservice/statistics/qfpdrop` | `query_statistics` | `qfpdrop / raw` |
| Monitoring: Qfp Drop Statistics | GET | `/dataservice/statistics/qfpdrop/aggregation` | `query_statistics` | `qfpdrop / aggregation` |
| Monitoring: Qfp Drop Statistics | POST | `/dataservice/statistics/qfpdrop/aggregation` | `query_statistics` | `qfpdrop / aggregation` |
| Monitoring: Qfp Drop Statistics | GET | `/dataservice/statistics/qfpdrop/doccount` | `query_statistics` | `qfpdrop / doccount` |
| Monitoring: Qfp Drop Statistics | POST | `/dataservice/statistics/qfpdrop/doccount` | `query_statistics` | `qfpdrop / doccount` |
| Monitoring: Qfp Drop Statistics | GET | `/dataservice/statistics/qfpdrop/fields` | `query_statistics` | `qfpdrop / fields` |
| Monitoring: Qfp Drop Statistics | GET | `/dataservice/statistics/qfpdrop/overview/{type}` | `get_monitoring_info` | `qfp-drop-overview` |
| Monitoring: Qfp Drop Statistics | GET | `/dataservice/statistics/qfpdrop/overview/droptype/{typename}` | `get_monitoring_info` | `qfp-drop-type` |
| Monitoring: Qfp Drop Statistics | GET | `/dataservice/statistics/qfpdrop/page` | `query_statistics` | `qfpdrop / page` |
| Monitoring: Qfp Drop Statistics | POST | `/dataservice/statistics/qfpdrop/page` | `query_statistics` | `qfpdrop / page` |
| Monitoring: Qfp Drop Statistics | GET | `/dataservice/statistics/qfpdrop/query/fields` | `query_statistics` | `qfpdrop / query-fields` |
| Monitoring: QoS | GET | `/dataservice/statistics/qos` | `query_statistics` | `qos / raw` |
| Monitoring: QoS | POST | `/dataservice/statistics/qos` | `query_statistics` | `qos / raw` |
| Monitoring: QoS | GET | `/dataservice/statistics/qos/aggregation` | `query_statistics` | `qos / aggregation` |
| Monitoring: QoS | POST | `/dataservice/statistics/qos/aggregation` | `query_statistics` | `qos / aggregation` |
| Monitoring: QoS | POST | `/dataservice/statistics/qos/app-agg/aggregation` | `query_statistics` | `qos / app-aggregation` |
| Monitoring: QoS | GET | `/dataservice/statistics/qos/doccount` | `query_statistics` | `qos / doccount` |
| Monitoring: QoS | POST | `/dataservice/statistics/qos/doccount` | `query_statistics` | `qos / doccount` |
| Monitoring: QoS | GET | `/dataservice/statistics/qos/fields` | `query_statistics` | `qos / fields` |
| Monitoring: QoS | GET | `/dataservice/statistics/qos/page` | `query_statistics` | `qos / page` |
| Monitoring: QoS | POST | `/dataservice/statistics/qos/page` | `query_statistics` | `qos / page` |
| Monitoring: QoS | GET | `/dataservice/statistics/qos/query/fields` | `query_statistics` | `qos / query-fields` |
| Monitoring: QoS | GET | `/dataservice/statistics/qos/session/summary` | `get_monitoring_info` | `qos-session-history` |
| Monitoring: SDRA | GET | `/dataservice/statistics/sdra/headends` | `get_monitoring_info` | `sdra-headends` |
| Monitoring: SDRA | GET | `/dataservice/statistics/sdra/sessions` | `get_monitoring_info` | `sdra-sessions` |
| Monitoring: Search | GET | `/dataservice/v1/search` | `get_monitoring_info` | `search` |
| Monitoring: Search | GET | `/dataservice/v1/search/categories` | `get_monitoring_info` | `search-categories` |
| Monitoring: Security Policy | GET | `/dataservice/security/device/health` | `get_device_security_realtime` | `security-device-health` |
| Monitoring: Security Policy | GET | `/dataservice/security/policy/devicelist` | `get_device_security_realtime` | `security-policy-devices` |
| Monitoring: Security Policy | POST | `/dataservice/security/policy/fwall/device` | `get_device_security_realtime` | `firewall-device-query` |
| Monitoring: Security Policy | POST | `/dataservice/security/policy/ips/device` | `get_device_security_realtime` | `ips-device-query` |
| Monitoring: Security Policy | POST | `/dataservice/security/policy/urlf/device` | `get_device_security_realtime` | `urlf-device-query` |
| Monitoring: Security Unified Logging Connection Events | GET | `/dataservice/statistics/sul/connections` | `query_statistics` | `sul-connections / raw` |
| Monitoring: Security Unified Logging Connection Events | POST | `/dataservice/statistics/sul/connections` | `query_statistics` | `sul-connections / raw` |
| Monitoring: Security Unified Logging Connection Events | GET | `/dataservice/statistics/sul/connections/aggregation` | `query_statistics` | `sul-connections / aggregation` |
| Monitoring: Security Unified Logging Connection Events | POST | `/dataservice/statistics/sul/connections/aggregation` | `query_statistics` | `sul-connections / aggregation` |
| Monitoring: Security Unified Logging Connection Events | POST | `/dataservice/statistics/sul/connections/app-agg/aggregation` | `query_statistics` | `sul-connections / app-aggregation` |
| Monitoring: Security Unified Logging Connection Events | GET | `/dataservice/statistics/sul/connections/doccount` | `query_statistics` | `sul-connections / doccount` |
| Monitoring: Security Unified Logging Connection Events | POST | `/dataservice/statistics/sul/connections/doccount` | `query_statistics` | `sul-connections / doccount` |
| Monitoring: Security Unified Logging Connection Events | GET | `/dataservice/statistics/sul/connections/fields` | `query_statistics` | `sul-connections / fields` |
| Monitoring: Security Unified Logging Connection Events | GET | `/dataservice/statistics/sul/connections/filter/policy_name/{policyType}` | `get_monitoring_info` | `sul-policy-names` |
| Monitoring: Security Unified Logging Connection Events | GET | `/dataservice/statistics/sul/connections/page` | `query_statistics` | `sul-connections / page` |
| Monitoring: Security Unified Logging Connection Events | POST | `/dataservice/statistics/sul/connections/page` | `query_statistics` | `sul-connections / page` |
| Monitoring: Security Unified Logging Connection Events | GET | `/dataservice/statistics/sul/connections/query/fields` | `query_statistics` | `sul-connections / query-fields` |
| Monitoring: Server Info | GET | `/dataservice/server/info` | `get_monitoring_info` | `server-info` |
| Monitoring: SiteHealth Monitor | GET | `/dataservice/statistics/sitehealth` | `query_statistics` | `sitehealth / raw` |
| Monitoring: SiteHealth Monitor | POST | `/dataservice/statistics/sitehealth` | `query_statistics` | `sitehealth / raw` |
| Monitoring: SiteHealth Monitor | GET | `/dataservice/statistics/sitehealth/aggregation` | `query_statistics` | `sitehealth / aggregation` |
| Monitoring: SiteHealth Monitor | POST | `/dataservice/statistics/sitehealth/aggregation` | `query_statistics` | `sitehealth / aggregation` |
| Monitoring: SiteHealth Monitor | GET | `/dataservice/statistics/sitehealth/common` | `get_monitoring_info` | `site-health` |
| Monitoring: SiteHealth Monitor | GET | `/dataservice/statistics/sitehealth/doccount` | `query_statistics` | `sitehealth / doccount` |
| Monitoring: SiteHealth Monitor | POST | `/dataservice/statistics/sitehealth/doccount` | `query_statistics` | `sitehealth / doccount` |
| Monitoring: SiteHealth Monitor | GET | `/dataservice/statistics/sitehealth/fields` | `query_statistics` | `sitehealth / fields` |
| Monitoring: SiteHealth Monitor | GET | `/dataservice/statistics/sitehealth/page` | `query_statistics` | `sitehealth / page` |
| Monitoring: SiteHealth Monitor | POST | `/dataservice/statistics/sitehealth/page` | `query_statistics` | `sitehealth / page` |
| Monitoring: SiteHealth Monitor | GET | `/dataservice/statistics/sitehealth/query/fields` | `query_statistics` | `sitehealth / query-fields` |
| Monitoring: SiteHealth Monitor | GET | `/dataservice/statistics/sitehealth/topology` | `get_monitoring_info` | `site-health-topology` |
| Monitoring: Stats Download | GET | `/dataservice/statistics/download/{processType}/fetchvManageList` | `get_monitoring_info` | `stats-download-managers` |
| Monitoring: Stats Processing | GET | `/dataservice/statistics` | `query_statistics` | `tunnel-health / raw` |
| Monitoring: Stats Processing | GET | `/dataservice/statistics/collect/thread/status` | `get_monitoring_info` | `stats-collect-threads` |
| Monitoring: Stats Processing | GET | `/dataservice/statistics/process/counters` | `get_monitoring_info` | `stats-process-counters` |
| Monitoring: Stats Processing | GET | `/dataservice/statistics/process/status` | `get_monitoring_info` | `stats-process-status` |
| Monitoring: Stats Processing | GET | `/dataservice/statistics/process/thread/status` | `get_monitoring_info` | `stats-process-threads` |
| Monitoring: Status | GET | `/dataservice/statistics/settings/disable/devicelist/{indexName}` | `get_monitoring_info` | `stats-disabled-devices` |
| Monitoring: Status | GET | `/dataservice/statistics/settings/status` | `get_monitoring_info` | `stats-settings` |
| Monitoring: Status | GET | `/dataservice/statistics/settings/status/device` | `get_monitoring_info` | `stats-settings-device` |
| Monitoring: Temperature Statistics | GET | `/dataservice/statistics/temperature` | `query_statistics` | `temperature / raw` |
| Monitoring: Temperature Statistics | POST | `/dataservice/statistics/temperature` | `query_statistics` | `temperature / raw` |
| Monitoring: Temperature Statistics | GET | `/dataservice/statistics/temperature/aggregation` | `query_statistics` | `temperature / aggregation` |
| Monitoring: Temperature Statistics | POST | `/dataservice/statistics/temperature/aggregation` | `query_statistics` | `temperature / aggregation` |
| Monitoring: Temperature Statistics | GET | `/dataservice/statistics/temperature/doccount` | `query_statistics` | `temperature / doccount` |
| Monitoring: Temperature Statistics | POST | `/dataservice/statistics/temperature/doccount` | `query_statistics` | `temperature / doccount` |
| Monitoring: Temperature Statistics | GET | `/dataservice/statistics/temperature/fields` | `query_statistics` | `temperature / fields` |
| Monitoring: Temperature Statistics | GET | `/dataservice/statistics/temperature/overview` | `get_monitoring_info` | `temperature-overview` |
| Monitoring: Temperature Statistics | GET | `/dataservice/statistics/temperature/page` | `query_statistics` | `temperature / page` |
| Monitoring: Temperature Statistics | POST | `/dataservice/statistics/temperature/page` | `query_statistics` | `temperature / page` |
| Monitoring: Temperature Statistics | GET | `/dataservice/statistics/temperature/query/fields` | `query_statistics` | `temperature / query-fields` |
| Monitoring: Tunnel Health | POST | `/dataservice/statistics` | `query_statistics` | `tunnel-health / raw` |
| Monitoring: Tunnel Health | GET | `/dataservice/statistics/aggregation` | `query_statistics` | `tunnel-health / aggregation` |
| Monitoring: Tunnel Health | POST | `/dataservice/statistics/aggregation` | `query_statistics` | `tunnel-health / aggregation` |
| Monitoring: Tunnel Health | GET | `/dataservice/statistics/doccount` | `query_statistics` | `tunnel-health / doccount` |
| Monitoring: Tunnel Health | POST | `/dataservice/statistics/doccount` | `query_statistics` | `tunnel-health / doccount` |
| Monitoring: Tunnel Health | GET | `/dataservice/statistics/fields` | `query_statistics` | `tunnel-health / fields` |
| Monitoring: Tunnel Health | GET | `/dataservice/statistics/page` | `query_statistics` | `tunnel-health / page` |
| Monitoring: Tunnel Health | POST | `/dataservice/statistics/page` | `query_statistics` | `tunnel-health / page` |
| Monitoring: Tunnel Health | GET | `/dataservice/statistics/query/fields` | `query_statistics` | `tunnel-health / query-fields` |
| Monitoring: Tunnel Health | GET | `/dataservice/statistics/tunnelhealth/history` | `get_monitoring_info` | `tunnel-health-history` |
| Monitoring: Tunnel Health | GET | `/dataservice/statistics/tunnelhealth/overview/{type}` | `get_monitoring_info` | `tunnel-health-overview` |
| Monitoring: Umbrella | GET | `/dataservice/statistics/umbrella` | `query_statistics` | `umbrella / raw` |
| Monitoring: Umbrella | POST | `/dataservice/statistics/umbrella` | `query_statistics` | `umbrella / raw` |
| Monitoring: Umbrella | GET | `/dataservice/statistics/umbrella/aggregation` | `query_statistics` | `umbrella / aggregation` |
| Monitoring: Umbrella | POST | `/dataservice/statistics/umbrella/aggregation` | `query_statistics` | `umbrella / aggregation` |
| Monitoring: Umbrella | GET | `/dataservice/statistics/umbrella/doccount` | `query_statistics` | `umbrella / doccount` |
| Monitoring: Umbrella | POST | `/dataservice/statistics/umbrella/doccount` | `query_statistics` | `umbrella / doccount` |
| Monitoring: Umbrella | GET | `/dataservice/statistics/umbrella/fields` | `query_statistics` | `umbrella / fields` |
| Monitoring: Umbrella | GET | `/dataservice/statistics/umbrella/page` | `query_statistics` | `umbrella / page` |
| Monitoring: Umbrella | POST | `/dataservice/statistics/umbrella/page` | `query_statistics` | `umbrella / page` |
| Monitoring: Umbrella | GET | `/dataservice/statistics/umbrella/query/fields` | `query_statistics` | `umbrella / query-fields` |
| Monitoring: Umbrella Patterns | GET | `/dataservice/statistics/fwall` | `query_statistics` | `fwall / raw` |
| Monitoring: Umbrella Patterns | POST | `/dataservice/statistics/fwall` | `query_statistics` | `fwall / raw` |
| Monitoring: Umbrella Patterns | GET | `/dataservice/statistics/fwall/aggregation` | `query_statistics` | `fwall / aggregation` |
| Monitoring: Umbrella Patterns | POST | `/dataservice/statistics/fwall/aggregation` | `query_statistics` | `fwall / aggregation` |
| Monitoring: Umbrella Patterns | GET | `/dataservice/statistics/fwall/doccount` | `query_statistics` | `fwall / doccount` |
| Monitoring: Umbrella Patterns | POST | `/dataservice/statistics/fwall/doccount` | `query_statistics` | `fwall / doccount` |
| Monitoring: Umbrella Patterns | GET | `/dataservice/statistics/fwall/fields` | `query_statistics` | `fwall / fields` |
| Monitoring: Umbrella Patterns | GET | `/dataservice/statistics/fwall/page` | `query_statistics` | `fwall / page` |
| Monitoring: Umbrella Patterns | POST | `/dataservice/statistics/fwall/page` | `query_statistics` | `fwall / page` |
| Monitoring: Umbrella Patterns | GET | `/dataservice/statistics/fwall/query/fields` | `query_statistics` | `fwall / query-fields` |
| Monitoring: Underlay Alarms | GET | `/dataservice/device/underlay/alarms/{type}` | `get_monitoring_info` | `underlay-alarms` |
| Monitoring: URL Filtering | GET | `/dataservice/statistics/urlf` | `query_statistics` | `urlf / raw` |
| Monitoring: URL Filtering | POST | `/dataservice/statistics/urlf` | `query_statistics` | `urlf / raw` |
| Monitoring: URL Filtering | GET | `/dataservice/statistics/urlf/aggregation` | `query_statistics` | `urlf / aggregation` |
| Monitoring: URL Filtering | POST | `/dataservice/statistics/urlf/aggregation` | `query_statistics` | `urlf / aggregation` |
| Monitoring: URL Filtering | GET | `/dataservice/statistics/urlf/doccount` | `query_statistics` | `urlf / doccount` |
| Monitoring: URL Filtering | POST | `/dataservice/statistics/urlf/doccount` | `query_statistics` | `urlf / doccount` |
| Monitoring: URL Filtering | GET | `/dataservice/statistics/urlf/fields` | `query_statistics` | `urlf / fields` |
| Monitoring: URL Filtering | GET | `/dataservice/statistics/urlf/page` | `query_statistics` | `urlf / page` |
| Monitoring: URL Filtering | POST | `/dataservice/statistics/urlf/page` | `query_statistics` | `urlf / page` |
| Monitoring: URL Filtering | GET | `/dataservice/statistics/urlf/query/fields` | `query_statistics` | `urlf / query-fields` |
| Monitoring: VNF Interface Statistics | GET | `/dataservice/statistics/vnfstatistics` | `query_statistics` | `vnfstatistics / raw` |
| Monitoring: VNF Interface Statistics | POST | `/dataservice/statistics/vnfstatistics` | `query_statistics` | `vnfstatistics / raw` |
| Monitoring: VNF Interface Statistics | GET | `/dataservice/statistics/vnfstatistics/aggregation` | `query_statistics` | `vnfstatistics / aggregation` |
| Monitoring: VNF Interface Statistics | POST | `/dataservice/statistics/vnfstatistics/aggregation` | `query_statistics` | `vnfstatistics / aggregation` |
| Monitoring: VNF Interface Statistics | GET | `/dataservice/statistics/vnfstatistics/doccount` | `query_statistics` | `vnfstatistics / doccount` |
| Monitoring: VNF Interface Statistics | POST | `/dataservice/statistics/vnfstatistics/doccount` | `query_statistics` | `vnfstatistics / doccount` |
| Monitoring: VNF Interface Statistics | GET | `/dataservice/statistics/vnfstatistics/fields` | `query_statistics` | `vnfstatistics / fields` |
| Monitoring: VNF Interface Statistics | GET | `/dataservice/statistics/vnfstatistics/page` | `query_statistics` | `vnfstatistics / page` |
| Monitoring: VNF Interface Statistics | POST | `/dataservice/statistics/vnfstatistics/page` | `query_statistics` | `vnfstatistics / page` |
| Monitoring: VNF Interface Statistics | GET | `/dataservice/statistics/vnfstatistics/query/fields` | `query_statistics` | `vnfstatistics / query-fields` |
| Monitoring: Wlan Client Info | GET | `/dataservice/statistics/wlanclientinfo` | `query_statistics` | `wlanclientinfo / raw` |
| Monitoring: Wlan Client Info | POST | `/dataservice/statistics/wlanclientinfo` | `query_statistics` | `wlanclientinfo / raw` |
| Monitoring: Wlan Client Info | GET | `/dataservice/statistics/wlanclientinfo/aggregation` | `query_statistics` | `wlanclientinfo / aggregation` |
| Monitoring: Wlan Client Info | POST | `/dataservice/statistics/wlanclientinfo/aggregation` | `query_statistics` | `wlanclientinfo / aggregation` |
| Monitoring: Wlan Client Info | GET | `/dataservice/statistics/wlanclientinfo/doccount` | `query_statistics` | `wlanclientinfo / doccount` |
| Monitoring: Wlan Client Info | POST | `/dataservice/statistics/wlanclientinfo/doccount` | `query_statistics` | `wlanclientinfo / doccount` |
| Monitoring: Wlan Client Info | GET | `/dataservice/statistics/wlanclientinfo/fields` | `query_statistics` | `wlanclientinfo / fields` |
| Monitoring: Wlan Client Info | GET | `/dataservice/statistics/wlanclientinfo/page` | `query_statistics` | `wlanclientinfo / page` |
| Monitoring: Wlan Client Info | POST | `/dataservice/statistics/wlanclientinfo/page` | `query_statistics` | `wlanclientinfo / page` |
| Monitoring: Wlan Client Info | GET | `/dataservice/statistics/wlanclientinfo/query/fields` | `query_statistics` | `wlanclientinfo / query-fields` |
| Real-Time: AAA | GET | `/dataservice/device/aaa/servers` | `get_device_system_realtime` | `aaa-servers` |
| Real-Time: AAA | GET | `/dataservice/device/aaa/users` | `get_device_system_realtime` | `aaa-users` |
| Real-Time: AAA | GET | `/dataservice/device/acl/matchcounter` | `get_device_system_realtime` | `acl-match-counters` |
| Real-Time: AAA | GET | `/dataservice/device/logging` | `get_device_system_realtime` | `logging` |
| Real-Time: AAA | GET | `/dataservice/device/unclaimed/vedges` | `get_device_system_realtime` | `unclaimed-vedges` |
| Real-Time: AAA | GET | `/dataservice/device/users` | `get_device_system_realtime` | `users` |
| Real-Time: AAA | GET | `/dataservice/device/users/list` | `get_device_system_realtime` | `users-list` |
| Real-Time: App Hosting | GET | `/dataservice/device/app-hosting/attached-devices` | `get_device_dataplane_realtime` | `app-hosting-attached-devices` |
| Real-Time: App Hosting | GET | `/dataservice/device/app-hosting/details` | `get_device_dataplane_realtime` | `app-hosting-details` |
| Real-Time: App Hosting | GET | `/dataservice/device/app-hosting/guest-routes` | `get_device_dataplane_realtime` | `app-hosting-guest-routes` |
| Real-Time: App Hosting | GET | `/dataservice/device/app-hosting/network-interfaces` | `get_device_dataplane_realtime` | `app-hosting-network-interfaces` |
| Real-Time: App Hosting | GET | `/dataservice/device/app-hosting/network-utilization` | `get_device_dataplane_realtime` | `app-hosting-network-utilization` |
| Real-Time: App Hosting | GET | `/dataservice/device/app-hosting/processes` | `get_device_dataplane_realtime` | `app-hosting-processes` |
| Real-Time: App Hosting | GET | `/dataservice/device/app-hosting/storage-utilization` | `get_device_dataplane_realtime` | `app-hosting-storage-utilization` |
| Real-Time: App Hosting | GET | `/dataservice/device/app-hosting/utilization` | `get_device_dataplane_realtime` | `app-hosting-utilization` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/active-flow-id` | `get_device_dataplane_realtime` | `appqoe-active-flow` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/appqoe-hput-stats` | `get_device_dataplane_realtime` | `appqoe-hput-stats` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/appqoe-nat-stats` | `get_device_dataplane_realtime` | `appqoe-nat-stats` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/appqoe-rm-resource` | `get_device_dataplane_realtime` | `appqoe-rm-resources` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/appqoe-rm-stats` | `get_device_dataplane_realtime` | `appqoe-rm-stats` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/appqoe-services-status` | `get_device_dataplane_realtime` | `appqoe-services-status` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/appqoe-sppi-pipe-resource` | `get_device_dataplane_realtime` | `appqoe-sppi-pipes` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/appqoe-sppi-queue-resource` | `get_device_dataplane_realtime` | `appqoe-sppi-queues` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/cluster-summary` | `get_device_dataplane_realtime` | `appqoe-cluster-summary` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/error-recent` | `get_device_dataplane_realtime` | `appqoe-recent-errors` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/expired-flow-id` | `get_device_dataplane_realtime` | `appqoe-expired-flow` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/flow-closed-error` | `get_device_dataplane_realtime` | `appqoe-flow-closed-errors` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/flow-expired` | `get_device_dataplane_realtime` | `appqoe-flows-expired` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/service-controllers` | `get_device_dataplane_realtime` | `appqoe-service-controllers` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/status` | `get_device_dataplane_realtime` | `appqoe-status` |
| Real-Time: Appqoe | GET | `/dataservice/device/appqoe/vpn-id` | `get_device_dataplane_realtime` | `appqoe-vpn-flows` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/history` | `get_bfd_summary` | `history` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/links` | `get_bfd_summary` | `links` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/sites/detail` | `get_bfd_summary` | `sites-detail` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/sites/summary` | `get_bfd_summary` | `sites-summary` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/state/device` | `get_bfd_summary` | `device-state` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/state/device/tloc` | `get_bfd_summary` | `device-tloc-state` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/state/device/tlocInterfaceMap` | `get_bfd_summary` | `tloc-interface-map` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/state/remoteSiteList` | `get_bfd_summary` | `remote-sites` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/status` | `get_bfd_summary` | `status` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/summary/device` | `get_bfd_summary` | `device-summary` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/tloc/detail` | `get_bfd_summary` | `tloc-detail` |
| Real-Time: Bridge | GET | `/dataservice/device/bridge/interface` | `get_device_interface_realtime` | `bridge-interfaces` |
| Real-Time: Bridge | GET | `/dataservice/device/bridge/mac` | `get_device_interface_realtime` | `bridge-mac` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/connection` | `get_device_interface_realtime` | `cellular-connection` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/dyingGasp` | `get_device_interface_realtime` | `cellular-dying-gasp` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/gps` | `get_device_interface_realtime` | `cellular-gps` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/hardware` | `get_device_interface_realtime` | `cellular-hardware` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/modem` | `get_device_interface_realtime` | `cellular-modem` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/network` | `get_device_interface_realtime` | `cellular-network` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/profiles` | `get_device_interface_realtime` | `cellular-profiles` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/radio` | `get_device_interface_realtime` | `cellular-radio` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/sessions` | `get_device_interface_realtime` | `cellular-sessions` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/status` | `get_device_interface_realtime` | `cellular-status` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/ursp/routes` | `get_device_interface_realtime` | `cellular-ursp-routes` |
| Real-Time: Cellular | GET | `/dataservice/device/cellular/ursp/rules` | `get_device_interface_realtime` | `cellular-ursp-rules` |
| Real-Time: Cellular AON Ipsec Interface  | GET | `/dataservice/device/cellularEiolte/ipsec/interface/counters` | `get_device_interface_realtime` | `eiolte-ipsec-counters` |
| Real-Time: Cellular AON Ipsec Interface  | GET | `/dataservice/device/cellularEiolte/ipsec/interface/session` | `get_device_interface_realtime` | `eiolte-ipsec-sessions` |
| Real-Time: Cellular EIOLTE Connection Service | GET | `/dataservice/device/cellularEiolte/connections` | `get_device_interface_realtime` | `eiolte-connections` |
| Real-Time: Cellular EIOLTE Connection Service | GET | `/dataservice/device/cellularEiolte/radio` | `get_device_interface_realtime` | `eiolte-radio` |
| Real-Time: Cellular EIOLTE Hardware Service  | GET | `/dataservice/device/cellularEiolte/hardware` | `get_device_interface_realtime` | `eiolte-hardware` |
| Real-Time: Cellular EIOLTE Network Service | GET | `/dataservice/device/cellularEiolte/network` | `get_device_interface_realtime` | `eiolte-network` |
| Real-Time: Cellular EIOLTE Sim Service | GET | `/dataservice/device/cellularEiolte/sim` | `get_device_interface_realtime` | `eiolte-sim` |
| Real-Time: CFM | GET | `/dataservice/device/cfm/mp/database` | `get_device_interface_realtime` | `cfm-database` |
| Real-Time: CFM | GET | `/dataservice/device/cfm/mp/local/mep` | `get_device_interface_realtime` | `cfm-local-meps` |
| Real-Time: CFM | GET | `/dataservice/device/cfm/mp/local/mip` | `get_device_interface_realtime` | `cfm-local-mips` |
| Real-Time: CFM | GET | `/dataservice/device/cfm/mp/remotemep` | `get_device_interface_realtime` | `cfm-remote-meps` |
| Real-Time: CloudExpress | GET | `/dataservice/device/cloudx/application/detail` | `get_device_dataplane_realtime` | `cloudx-application-detail` |
| Real-Time: CloudExpress | GET | `/dataservice/device/cloudx/applications` | `get_device_dataplane_realtime` | `cloudx-applications` |
| Real-Time: CloudExpress | GET | `/dataservice/device/cloudx/gatewayexits` | `get_device_dataplane_realtime` | `cloudx-gateway-exits` |
| Real-Time: CloudExpress | GET | `/dataservice/device/cloudx/loadbalance` | `get_device_dataplane_realtime` | `cloudx-load-balance` |
| Real-Time: CloudExpress | GET | `/dataservice/device/cloudx/localexits` | `get_device_dataplane_realtime` | `cloudx-local-exits` |
| Real-Time: Commit List | GET | `/dataservice/device/configuration/commit-list` | `get_device_system_realtime` | `commit-list` |
| Real-Time: Container Lifecycle | GET | `/dataservice/device/csp/containers/container` | `get_device_system_realtime` | `nfvis-containers` |
| Real-Time: Crash Log | GET | `/dataservice/device/crashlog` | `get_device_system_realtime` | `crash-logs` |
| Real-Time: Crash Log | GET | `/dataservice/device/crashlog/details` | `get_device_system_realtime` | `crash-logs-all` |
| Real-Time: Crash Log | GET | `/dataservice/device/crashlog/log` | `get_device_system_realtime` | `crash-log` |
| Real-Time: Crash Log | GET | `/dataservice/device/crashlog/synced` | `get_device_system_realtime` | `crash-logs (synced: true)` |
| Real-Time: Device Control | GET | `/dataservice/device/control/connectionsinfo` | `get_control_summary` | `connections-info` |
| Real-Time: Device Control | GET | `/dataservice/device/control/regionconnections` | `get_control_summary` | `region-connections` |
| Real-Time: Device Control | GET | `/dataservice/device/control/summary/device` | `get_control_summary` | `device-summary` |
| Real-Time: Device Control | GET | `/dataservice/device/control/waninterface/color` | `get_control_summary` | `wan-interface-color` |
| Real-Time: Device Feature List | GET | `/dataservice/device/featurelist` | `get_device_system_realtime` | `feature-list` |
| Real-Time: Device Feature List | GET | `/dataservice/device/featurelist/synced` | `get_device_system_realtime` | `feature-list (synced: true)` |
| Real-Time: Device System Stats | GET | `/dataservice/statistics/system` | `query_statistics` | `system / raw` |
| Real-Time: Device System Stats | POST | `/dataservice/statistics/system` | `query_statistics` | `system / raw` |
| Real-Time: Device System Stats | GET | `/dataservice/statistics/system/aggregation` | `query_statistics` | `system / aggregation` |
| Real-Time: Device System Stats | POST | `/dataservice/statistics/system/aggregation` | `query_statistics` | `system / aggregation` |
| Real-Time: Device System Stats | GET | `/dataservice/statistics/system/cpu` | `get_device_system_realtime` | `system-cpu` |
| Real-Time: Device System Stats | GET | `/dataservice/statistics/system/doccount` | `query_statistics` | `system / doccount` |
| Real-Time: Device System Stats | POST | `/dataservice/statistics/system/doccount` | `query_statistics` | `system / doccount` |
| Real-Time: Device System Stats | GET | `/dataservice/statistics/system/fields` | `query_statistics` | `system / fields` |
| Real-Time: Device System Stats | GET | `/dataservice/statistics/system/memory` | `get_device_system_realtime` | `system-memory` |
| Real-Time: Device System Stats | GET | `/dataservice/statistics/system/page` | `query_statistics` | `system / page` |
| Real-Time: Device System Stats | POST | `/dataservice/statistics/system/page` | `query_statistics` | `system / page` |
| Real-Time: Device System Stats | GET | `/dataservice/statistics/system/query/fields` | `query_statistics` | `system / query-fields` |
| Real-Time: device/vlan | GET | `/dataservice/device/vlan` | `get_device_interface_realtime` | `vlan` |
| Real-Time: DHCP | GET | `/dataservice/device/dhcp/client` | `get_device_interface_realtime` | `dhcp-client` |
| Real-Time: DHCP | GET | `/dataservice/device/dhcp/interface` | `get_device_interface_realtime` | `dhcp-interface` |
| Real-Time: DHCP | GET | `/dataservice/device/dhcp/server` | `get_device_interface_realtime` | `dhcp-server` |
| Real-Time: Dns Defense | GET | `/dataservice/device/dns/defense/device-registration` | `get_device_security_realtime` | `dns-defense-registration` |
| Real-Time: Dns Defense | GET | `/dataservice/device/dns/defense/info` | `get_device_security_realtime` | `dns-defense-info` |
| Real-Time: DOT1x | GET | `/dataservice/device/dot1x/clients` | `get_device_interface_realtime` | `dot1x-clients` |
| Real-Time: DOT1x | GET | `/dataservice/device/dot1x/interfaces` | `get_device_interface_realtime` | `dot1x-interfaces` |
| Real-Time: DOT1x | GET | `/dataservice/device/dot1x/radius` | `get_device_interface_realtime` | `dot1x-radius` |
| Real-Time: DPI | GET | `/dataservice/device/dpi/application-mapping` | `get_device_dataplane_realtime` | `dpi-application-mapping` |
| Real-Time: DPI | GET | `/dataservice/device/dpi/application/fields` | `get_device_dataplane_realtime` | `dpi-application-fields` |
| Real-Time: DPI | GET | `/dataservice/device/dpi/applications` | `get_device_dataplane_realtime` | `dpi-applications` |
| Real-Time: DPI | GET | `/dataservice/device/dpi/common/applications` | `get_device_dataplane_realtime` | `dpi-common-applications` |
| Real-Time: DPI | GET | `/dataservice/device/dpi/device/fields` | `get_device_dataplane_realtime` | `dpi-device-fields` |
| Real-Time: DPI | GET | `/dataservice/device/dpi/devicedetails/fields` | `get_device_dataplane_realtime` | `dpi-device-details-fields` |
| Real-Time: DPI | GET | `/dataservice/device/dpi/flows` | `get_device_dataplane_realtime` | `dpi-flows` |
| Real-Time: DPI | GET | `/dataservice/device/dpi/qosmos-static/applications` | `get_device_dataplane_realtime` | `dpi-qosmos-static-applications` |
| Real-Time: DPI | GET | `/dataservice/device/dpi/summary` | `get_device_dataplane_realtime` | `dpi-summary` |
| Real-Time: DPI | GET | `/dataservice/device/dpi/supported-applications` | `get_device_dataplane_realtime` | `dpi-supported-applications` |
| Real-Time: DRE | GET | `/dataservice/device/dre/auto-bypass-stats` | `get_device_dataplane_realtime` | `dre-auto-bypass` |
| Real-Time: DRE | GET | `/dataservice/device/dre/dre-stats` | `get_device_dataplane_realtime` | `dre-stats` |
| Real-Time: DRE | GET | `/dataservice/device/dre/dre-status` | `get_device_dataplane_realtime` | `dre-status` |
| Real-Time: DRE | GET | `/dataservice/device/dre/peer-stats` | `get_device_dataplane_realtime` | `dre-peer-stats` |
| Real-Time: Dual Static Route Tracker Service | GET | `/dataservice/device/dualStaticRouteTracker` | `get_device_dataplane_realtime` | `dual-static-route-trackers` |
| Real-Time: Endpoint Tracker Group Service | GET | `/dataservice/device/endpointTrackerGroup` | `get_device_dataplane_realtime` | `endpoint-tracker-groups` |
| Real-Time: Endpoint Tracker Service | GET | `/dataservice/device/endpointTracker` | `get_device_dataplane_realtime` | `endpoint-trackers` |
| Real-Time: Geo-fencing | GET | `/dataservice/device/geofence/status` | `get_device_system_realtime` | `geofence-status` |
| Real-Time: GNSS | GET | `/dataservice/device/gnss/gnss-devices` | `get_device_system_realtime` | `gnss-devices` |
| Real-Time: GNSS | GET | `/dataservice/device/gnss/gnss-location` | `get_device_system_realtime` | `gnss-location` |
| Real-Time: GNSS | GET | `/dataservice/device/gnss/gnss-satellite` | `get_device_system_realtime` | `gnss-satellites` |
| Real-Time: GNSS | GET | `/dataservice/device/gnss/gnss-status` | `get_device_system_realtime` | `gnss-status` |
| Real-Time: GNSS | GET | `/dataservice/device/gnss/gnss-time` | `get_device_system_realtime` | `gnss-time` |
| Real-Time: Hardware | GET | `/dataservice/device/hardware/alarms` | `get_device_system_realtime` | `hardware-alarms` |
| Real-Time: Hardware | GET | `/dataservice/device/hardware/environment` | `get_device_system_realtime` | `hardware-environment` |
| Real-Time: Hardware | GET | `/dataservice/device/hardware/errors` | `get_device_system_realtime` | `hardware-errors` |
| Real-Time: Hardware | GET | `/dataservice/device/hardware/inventory` | `get_device_system_realtime` | `hardware-inventory` |
| Real-Time: Hardware | GET | `/dataservice/device/hardware/status/summary` | `get_device_system_realtime` | `hardware-status` |
| Real-Time: Hardware | GET | `/dataservice/device/hardware/synced/alarms` | `get_device_system_realtime` | `hardware-alarms (synced: true)` |
| Real-Time: Hardware | GET | `/dataservice/device/hardware/synced/environment` | `get_device_system_realtime` | `hardware-environment (synced: true)` |
| Real-Time: Hardware | GET | `/dataservice/device/hardware/synced/inventory` | `get_device_system_realtime` | `hardware-inventory (synced: true)` |
| Real-Time: Hardware | GET | `/dataservice/device/hardware/system` | `get_device_system_realtime` | `hardware-system` |
| Real-Time: Hardware | GET | `/dataservice/device/hardware/threshold` | `get_device_system_realtime` | `hardware-threshold` |
| Real-Time: Ignition Status | GET | `/dataservice/device/ignition/status` | `get_device_system_realtime` | `ignition-status` |
| Real-Time: Insecure Device Configuration | GET | `/dataservice/device/insecure-config` | `get_device_system_realtime` | `insecure-config` |
| Real-Time: Interface | GET | `/dataservice/device/interface/arp_stats` | `get_device_interface_realtime` | `interface-arp-stats` |
| Real-Time: Interface | GET | `/dataservice/device/interface/error_stats` | `get_device_interface_realtime` | `interface-errors` |
| Real-Time: Interface | GET | `/dataservice/device/interface/pkt_size` | `get_device_interface_realtime` | `interface-packet-sizes` |
| Real-Time: Interface | GET | `/dataservice/device/interface/port_stats` | `get_device_interface_realtime` | `interface-ports` |
| Real-Time: Interface | GET | `/dataservice/device/interface/qosStats` | `get_device_interface_realtime` | `interface-qos` |
| Real-Time: Interface | GET | `/dataservice/device/interface/queue_stats` | `get_device_interface_realtime` | `interface-queues` |
| Real-Time: Interface | GET | `/dataservice/device/interface/serial` | `get_device_interface_realtime` | `interface-serial` |
| Real-Time: Interface | GET | `/dataservice/device/interface/stats` | `get_device_interface_realtime` | `interface-stats` |
| Real-Time: Interface | GET | `/dataservice/device/interface/trustsec` | `get_device_interface_realtime` | `interface-trustsec` |
| Real-Time: Interface | GET | `/dataservice/device/interface/vpn` | `get_device_interface_realtime` | `interface-vpn` |
| Real-Time: IP | GET | `/dataservice/device/ip/fib` | `get_device_dataplane_realtime` | `fib` |
| Real-Time: IP | GET | `/dataservice/device/ip/nat/filter` | `get_device_dataplane_realtime` | `nat-filters` |
| Real-Time: IP | GET | `/dataservice/device/ip/nat/interface` | `get_device_dataplane_realtime` | `nat-interfaces` |
| Real-Time: IP | GET | `/dataservice/device/ip/nat/interfacestatistics` | `get_device_dataplane_realtime` | `nat-interface-stats` |
| Real-Time: IP | GET | `/dataservice/device/ip/nat/translation` | `get_device_dataplane_realtime` | `nat-translations` |
| Real-Time: IP | GET | `/dataservice/device/ip/routetable` | `get_device_dataplane_realtime` | `route-table` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/identity` | `get_device_security_realtime` | `ipsec-identity` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/ike/inbound` | `get_device_security_realtime` | `ipsec-ike-inbound` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/ike/outbound` | `get_device_security_realtime` | `ipsec-ike-outbound` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/ike/sessions` | `get_device_security_realtime` | `ipsec-ike-sessions` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/ikev1` | `get_device_security_realtime` | `ipsec-ikev1` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/ikev2` | `get_device_security_realtime` | `ipsec-ikev2` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/inbound` | `get_device_security_realtime` | `ipsec-inbound` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/localsa` | `get_device_security_realtime` | `ipsec-local-sa` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/outbound` | `get_device_security_realtime` | `ipsec-outbound` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/pwk/inbound` | `get_device_security_realtime` | `ipsec-pwk-inbound` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/pwk/localsa` | `get_device_security_realtime` | `ipsec-pwk-local-sa` |
| Real-Time: IPsec | GET | `/dataservice/device/ipsec/pwk/outbound` | `get_device_security_realtime` | `ipsec-pwk-outbound` |
| Real-Time: IPv4 FIB | GET | `/dataservice/device/ip/v4fib` | `get_device_dataplane_realtime` | `ipv4-fib` |
| Real-Time: Lacp | GET | `/dataservice/device/lacp/info` | `get_device_interface_realtime` | `lacp-info` |
| Real-Time: Lacp | GET | `/dataservice/device/lacp/members` | `get_device_interface_realtime` | `lacp-members` |
| Real-Time: License Info | GET | `/dataservice/device/license/evaluation` | `get_device_system_realtime` | `license-evaluation` |
| Real-Time: License Info | GET | `/dataservice/device/license/pak` | `get_device_system_realtime` | `license-pak` |
| Real-Time: License Info | GET | `/dataservice/device/license/privacy` | `get_device_system_realtime` | `license-privacy` |
| Real-Time: License Info | GET | `/dataservice/device/license/registration` | `get_device_system_realtime` | `license-registration` |
| Real-Time: License Info | GET | `/dataservice/device/license/udi` | `get_device_system_realtime` | `license-udi` |
| Real-Time: License Info | GET | `/dataservice/device/license/usage` | `get_device_system_realtime` | `license-usage` |
| Real-Time: Lpshield | GET | `/dataservice/device/system/lpshield` | `get_device_system_realtime` | `lpshield` |
| Real-Time: LTE450 Cellular | GET | `/dataservice/device/lte450Cellular/hardware` | `get_device_interface_realtime` | `lte450-hardware` |
| Real-Time: LTE450 Cellular | GET | `/dataservice/device/lte450Cellular/network` | `get_device_interface_realtime` | `lte450-network` |
| Real-Time: LTE450 Cellular | GET | `/dataservice/device/lte450Cellular/radio` | `get_device_interface_realtime` | `lte450-radio` |
| Real-Time: NetworkHub Resources | GET | `/dataservice/device/csp/resources/cpu-info/allocation` | `get_device_system_realtime` | `nfvis-cpu-allocation` |
| Real-Time: NetworkHub Resources | GET | `/dataservice/device/csp/resources/cpu-info/cpus` | `get_device_system_realtime` | `nfvis-cpus` |
| Real-Time: NetworkHub Resources | GET | `/dataservice/device/csp/resources/cpu-info/vnfs` | `get_device_system_realtime` | `nfvis-vnf-cpus` |
| Real-Time: Next Generation Firewall Update Status | GET | `/dataservice/device/ngfw/engine-status` | `get_device_security_realtime` | `ngfw-engine` |
| Real-Time: Next Generation Firewall Update Status | GET | `/dataservice/device/ngfw/lsp-update-status` | `get_device_security_realtime` | `ngfw-lsp-update` |
| Real-Time: Next Generation Firewall Update Status | GET | `/dataservice/device/ngfw/vdb-update-status` | `get_device_security_realtime` | `ngfw-vdb-update` |
| Real-Time: Next Generation Firewall Update Status | GET | `/dataservice/device/ngfw/version-status` | `get_device_security_realtime` | `ngfw-version` |
| Real-Time: NMS | GET | `/dataservice/device/nms/running` | `get_device_system_realtime` | `nms-running` |
| Real-Time: NTP | GET | `/dataservice/device/ntp/associations` | `get_device_system_realtime` | `ntp-associations` |
| Real-Time: NTP | GET | `/dataservice/device/ntp/peer` | `get_device_system_realtime` | `ntp-peers` |
| Real-Time: NTP | GET | `/dataservice/device/ntp/status` | `get_device_system_realtime` | `ntp-status` |
| Real-Time: NTP | GET | `/dataservice/device/virtualApplication/te` | `get_device_system_realtime` | `virtual-app-te` |
| Real-Time: NTP | GET | `/dataservice/device/virtualApplication/utd` | `get_device_system_realtime` | `virtual-app-utd` |
| Real-Time: NTP | GET | `/dataservice/device/virtualApplication/waas` | `get_device_system_realtime` | `virtual-app-waas` |
| Real-Time: PIM | GET | `/dataservice/device/ppp/interface` | `get_device_interface_realtime` | `ppp-interfaces` |
| Real-Time: Pki Trustpoint | GET | `/dataservice/device/pki/trustpoint` | `get_device_system_realtime` | `pki-trustpoints` |
| Real-Time: Policer | GET | `/dataservice/device/policer` | `get_device_security_realtime` | `policer` |
| Real-Time: Policy | GET | `/dataservice/device/policy/accesslistassociations` | `get_device_security_realtime` | `policy-acl-associations` |
| Real-Time: Policy | GET | `/dataservice/device/policy/accesslistcounters` | `get_device_security_realtime` | `policy-acl-counters` |
| Real-Time: Policy | GET | `/dataservice/device/policy/accesslistnames` | `get_device_security_realtime` | `policy-acl-names` |
| Real-Time: Policy | GET | `/dataservice/device/policy/accesslistpolicers` | `get_device_security_realtime` | `policy-acl-policers` |
| Real-Time: Policy | GET | `/dataservice/device/policy/approutepolicyfilter` | `get_device_security_realtime` | `policy-approute-filter` |
| Real-Time: Policy | GET | `/dataservice/device/policy/datapolicyfilter` | `get_device_security_realtime` | `policy-data-filter` |
| Real-Time: Policy | GET | `/dataservice/device/policy/filtermemoryusage` | `get_device_security_realtime` | `policy-filter-memory` |
| Real-Time: Policy | GET | `/dataservice/device/policy/iptosgtbindings` | `get_device_security_realtime` | `identity-ip-sgt-bindings` |
| Real-Time: Policy | GET | `/dataservice/device/policy/iptouserbindings` | `get_device_security_realtime` | `identity-ip-user-bindings` |
| Real-Time: Policy | GET | `/dataservice/device/policy/pxgridstatus` | `get_device_security_realtime` | `pxgrid-status` |
| Real-Time: Policy | GET | `/dataservice/device/policy/pxgridusersessions` | `get_device_security_realtime` | `pxgrid-user-sessions` |
| Real-Time: Policy | GET | `/dataservice/device/policy/qosmapinfo` | `get_device_security_realtime` | `policy-qos-map` |
| Real-Time: Policy | GET | `/dataservice/device/policy/qosschedulerinfo` | `get_device_security_realtime` | `policy-qos-scheduler` |
| Real-Time: Policy | GET | `/dataservice/device/policy/rewriteassociations` | `get_device_security_realtime` | `policy-rewrite-associations` |
| Real-Time: Policy | GET | `/dataservice/device/policy/userusergroupbindings` | `get_device_security_realtime` | `identity-user-group-bindings` |
| Real-Time: Policy | GET | `/dataservice/device/policy/vsmart` | `get_device_security_realtime` | `policy-from-controller` |
| Real-Time: Policy | GET | `/dataservice/device/policy/zbfwdropstatistics` | `get_device_security_realtime` | `zbfw-drops` |
| Real-Time: Policy | GET | `/dataservice/device/policy/zbfwstatistics` | `get_device_security_realtime` | `zbfw-statistics` |
| Real-Time: Policy | GET | `/dataservice/device/policy/zonepairsessions` | `get_device_security_realtime` | `zone-pair-sessions` |
| Real-Time: Policy | GET | `/dataservice/device/policy/zonepairstatistics` | `get_device_security_realtime` | `zone-pair-statistics` |
| Real-Time: Policy | GET | `/dataservice/device/policy/zonepolicyfilter` | `get_device_security_realtime` | `zone-policy-filters` |
| Real-Time: Power Consumption | GET | `/dataservice/device/powerconsumption` | `get_device_system_realtime` | `power-consumption` |
| Real-Time: Power Management | GET | `/dataservice/device/powermgmt/status` | `get_device_system_realtime` | `power-status` |
| Real-Time: Power Management Daily History | GET | `/dataservice/device/powermgmt/history/daily` | `get_device_system_realtime` | `power-history-daily` |
| Real-Time: Power Management Hourly History | GET | `/dataservice/device/powermgmt/history/hourly` | `get_device_system_realtime` | `power-history-hourly` |
| Real-Time: PPPoE | GET | `/dataservice/device/pppoe/session` | `get_device_interface_realtime` | `pppoe-sessions` |
| Real-Time: PPPoE | GET | `/dataservice/device/pppoe/statistic` | `get_device_interface_realtime` | `pppoe-statistics` |
| Real-Time: QFP | GET | `/dataservice/device/qfp/classificationmem` | `get_device_dataplane_realtime` | `qfp-classification-memory` |
| Real-Time: QFP | GET | `/dataservice/device/qfp/classificationtcam` | `get_device_dataplane_realtime` | `qfp-classification-tcam` |
| Real-Time: QFP | GET | `/dataservice/device/qfp/cpustat` | `get_device_dataplane_realtime` | `qfp-cpu` |
| Real-Time: QFP | GET | `/dataservice/device/qfp/memstat` | `get_device_dataplane_realtime` | `qfp-memory` |
| Real-Time: QFP | GET | `/dataservice/device/qfp/qfpdrop` | `get_device_dataplane_realtime` | `qfp-drops` |
| Real-Time: QoS | GET | `/dataservice/device/qos/session/details` | `get_device_dataplane_realtime` | `qos-session-details` |
| Real-Time: QoS | GET | `/dataservice/device/qos/session/summary` | `get_device_dataplane_realtime` | `qos-sessions` |
| Real-Time: QoS | POST | `/dataservice/device/qos/session/summary` | `get_device_dataplane_realtime` | `qos-sessions-query` |
| Real-Time: Raw Socket | GET | `/dataservice/device/rawsocket/tcp-session` | `get_device_interface_realtime` | `rawsocket-tcp-sessions` |
| Real-Time: Raw Socket | GET | `/dataservice/device/rawsocket/tcp-session-local` | `get_device_interface_realtime` | `rawsocket-tcp-sessions-local` |
| Real-Time: Raw Socket | GET | `/dataservice/device/rawsocket/tcp-statistics` | `get_device_interface_realtime` | `rawsocket-tcp-stats` |
| Real-Time: Raw Socket | GET | `/dataservice/device/rawsocket/udp-session` | `get_device_interface_realtime` | `rawsocket-udp-sessions` |
| Real-Time: Raw Socket | GET | `/dataservice/device/rawsocket/udp-session-local` | `get_device_interface_realtime` | `rawsocket-udp-sessions-local` |
| Real-Time: Raw Socket | GET | `/dataservice/device/rawsocket/udp-statistics` | `get_device_interface_realtime` | `rawsocket-udp-stats` |
| Real-Time: RBAC | GET | `/dataservice/device/csp/pnic` | `get_device_system_realtime` | `nfvis-pnic` |
| Real-Time: RBAC | GET | `/dataservice/device/csp/pnic/synced` | `get_device_system_realtime` | `nfvis-pnic (synced: true)` |
| Real-Time: RBAC | GET | `/dataservice/device/csp/rbac` | `get_device_system_realtime` | `nfvis-rbac` |
| Real-Time: Reboot History | GET | `/dataservice/device/reboothistory` | `get_device_system_realtime` | `reboot-history` |
| Real-Time: Reboot History | GET | `/dataservice/device/reboothistory/details` | `get_device_system_realtime` | `reboot-history-all` |
| Real-Time: Reboot History | GET | `/dataservice/device/reboothistory/synced` | `get_device_system_realtime` | `reboot-history (synced: true)` |
| Real-Time: SDWAN Statistics | GET | `/dataservice/device/sdwan-global-drop-statistics` | `get_device_dataplane_realtime` | `sdwan-drop-statistics` |
| Real-Time: Security | GET | `/dataservice/device/security/information` | `get_device_security_realtime` | `security-info` |
| Real-Time: SFP | GET | `/dataservice/device/sfp/detail` | `get_device_system_realtime` | `sfp-detail` |
| Real-Time: SFP | GET | `/dataservice/device/sfp/diagnostic` | `get_device_system_realtime` | `sfp-diagnostic` |
| Real-Time: SFP | GET | `/dataservice/device/sfp/diagnosticMeasurementAlarm` | `get_device_system_realtime` | `sfp-alarms` |
| Real-Time: SFP | GET | `/dataservice/device/sfp/diagnosticMeasurementValue` | `get_device_system_realtime` | `sfp-measurements` |
| Real-Time: Show On Demand Local | GET | `/dataservice/device/ondemand/local` | `get_device_system_realtime` | `ondemand-local` |
| Real-Time: Show On Demand Remote | GET | `/dataservice/device/ondemand/remote` | `get_device_system_realtime` | `ondemand-remote` |
| Real-Time: SIG | GET | `/dataservice/device/sig/getSigTunnelList` | `get_device_security_realtime` | `sig-tunnels` |
| Real-Time: SIG | GET | `/dataservice/device/sig/getSigTunnelTotal` | `get_device_security_realtime` | `sig-tunnel-total` |
| Real-Time: SIG | GET | `/dataservice/device/sig/tunnelDashboard` | `get_device_security_realtime` | `sig-dashboard` |
| Real-Time: SIG | GET | `/dataservice/device/sig/umbrella/tunnels` | `get_device_security_realtime` | `sig-umbrella-tunnels` |
| Real-Time: SIG | GET | `/dataservice/device/sig/zscaler/tunnels` | `get_device_security_realtime` | `sig-zscaler-tunnels` |
| Real-Time: Software | GET | `/dataservice/device/smu` | `get_device_system_realtime` | `smu` |
| Real-Time: Software | GET | `/dataservice/device/smu/synced` | `get_device_system_realtime` | `smu (synced: true)` |
| Real-Time: Software | GET | `/dataservice/device/software` | `get_device_system_realtime` | `software` |
| Real-Time: Software | GET | `/dataservice/device/software/synced` | `get_device_system_realtime` | `software (synced: true)` |
| Real-Time: SSE | GET | `/dataservice/device/sse/tunnels` | `get_device_security_realtime` | `sse-tunnels` |
| Real-Time: Sslproxy | GET | `/dataservice/device/sslproxy/statistics` | `get_device_security_realtime` | `sslproxy-statistics` |
| Real-Time: Sslproxy | GET | `/dataservice/device/sslproxy/status` | `get_device_security_realtime` | `sslproxy-status` |
| Real-Time: Static Route Tracker Service | GET | `/dataservice/device/staticRouteTracker` | `get_device_dataplane_realtime` | `static-route-trackers` |
| Real-Time: Switchport | GET | `/dataservice/device/switchport` | `get_device_interface_realtime` | `switchport` |
| Real-Time: System | GET | `/dataservice/device/csp/system/native` | `get_device_system_realtime` | `nfvis-system-native` |
| Real-Time: System | GET | `/dataservice/device/csp/system/processlist` | `get_device_system_realtime` | `nfvis-processes` |
| Real-Time: System | GET | `/dataservice/device/csp/system/settings` | `get_device_system_realtime` | `nfvis-settings` |
| Real-Time: System | GET | `/dataservice/device/csp/system/status` | `get_device_system_realtime` | `nfvis-status` |
| Real-Time: System | GET | `/dataservice/device/system/clock` | `get_device_system_realtime` | `system-clock` |
| Real-Time: System | GET | `/dataservice/device/system/info` | `get_device_system_realtime` | `system-info` |
| Real-Time: System | GET | `/dataservice/device/system/statistics` | `get_device_system_realtime` | `system-statistics` |
| Real-Time: TCP Optimization | GET | `/dataservice/device/tcpopt/activeflows` | `get_device_dataplane_realtime` | `tcpopt-active-flows` |
| Real-Time: TCP Optimization | GET | `/dataservice/device/tcpopt/expiredflows` | `get_device_dataplane_realtime` | `tcpopt-expired-flows` |
| Real-Time: TCP Optimization | GET | `/dataservice/device/tcpopt/summary` | `get_device_dataplane_realtime` | `tcpopt-summary` |
| Real-Time: Tcpproxy | GET | `/dataservice/device/tcpproxy/statistics` | `get_device_dataplane_realtime` | `tcpproxy-statistics` |
| Real-Time: Tcpproxy | GET | `/dataservice/device/tcpproxy/status` | `get_device_dataplane_realtime` | `tcpproxy-status` |
| Real-Time: Tools | GET | `/dataservice/device/tools/netstat` | `get_device_system_realtime` | `tools-netstat` |
| Real-Time: Tools | GET | `/dataservice/device/tools/nslookup` | `get_device_system_realtime` | `tools-nslookup` |
| Real-Time: Tools | GET | `/dataservice/device/tools/realtimeinfo` | `get_device_system_realtime` | `tools-realtime-info` |
| Real-Time: Tools | GET | `/dataservice/device/tools/ss` | `get_device_system_realtime` | `tools-ss` |
| Real-Time: Tools | GET | `/dataservice/device/tools/system-netfilter` | `get_device_system_realtime` | `tools-netfilter` |
| Real-Time: Transport | GET | `/dataservice/device/transport/connection` | `get_device_interface_realtime` | `transport-connections` |
| Real-Time: Trustsec | GET | `/dataservice/device/ctsPac` | `get_device_security_realtime` | `trustsec-pac` |
| Real-Time: Trustsec | GET | `/dataservice/device/environmentData` | `get_device_security_realtime` | `trustsec-environment` |
| Real-Time: Trustsec | GET | `/dataservice/device/environmentData/radiusServer` | `get_device_security_realtime` | `trustsec-radius` |
| Real-Time: Trustsec | GET | `/dataservice/device/roleBasedCounters` | `get_device_security_realtime` | `trustsec-counters` |
| Real-Time: Trustsec | GET | `/dataservice/device/roleBasedPermissions` | `get_device_security_realtime` | `trustsec-permissions` |
| Real-Time: Trustsec | GET | `/dataservice/device/roleBasedSgtMap` | `get_device_security_realtime` | `trustsec-sgt-map` |
| Real-Time: Trustsec | GET | `/dataservice/device/sxpConnections` | `get_device_security_realtime` | `trustsec-sxp` |
| Real-Time: Tunnel | GET | `/dataservice/device/tunnel/bfd_statistics` | `get_device_dataplane_realtime` | `tunnel-bfd-statistics` |
| Real-Time: Tunnel | GET | `/dataservice/device/tunnel/fec_statistics` | `get_device_dataplane_realtime` | `tunnel-fec-statistics` |
| Real-Time: Tunnel | GET | `/dataservice/device/tunnel/gre-keepalives` | `get_device_dataplane_realtime` | `tunnel-gre-keepalives` |
| Real-Time: Tunnel | GET | `/dataservice/device/tunnel/ipsec_statistics` | `get_device_dataplane_realtime` | `tunnel-ipsec-statistics` |
| Real-Time: Tunnel | GET | `/dataservice/device/tunnel/packet-duplicate` | `get_device_dataplane_realtime` | `tunnel-packet-duplicate` |
| Real-Time: Tunnel | GET | `/dataservice/device/tunnel/statistics` | `get_device_dataplane_realtime` | `tunnel-statistics` |
| Real-Time: Ucse | GET | `/dataservice/device/ucse/stats` | `get_device_system_realtime` | `ucse-stats` |
| Real-Time: Umbrella | GET | `/dataservice/device/umbrella/device-registration` | `get_device_security_realtime` | `umbrella-registration` |
| Real-Time: Umbrella | GET | `/dataservice/device/umbrella/dnscrypt` | `get_device_security_realtime` | `umbrella-dnscrypt` |
| Real-Time: Umbrella | GET | `/dataservice/device/umbrella/dp-stats` | `get_device_security_realtime` | `umbrella-dp-stats` |
| Real-Time: Umbrella | GET | `/dataservice/device/umbrella/overview` | `get_device_security_realtime` | `umbrella-overview` |
| Real-Time: Umbrella | GET | `/dataservice/device/umbrella/umbrella-config` | `get_device_security_realtime` | `umbrella-config` |
| Real-Time: UTD | GET | `/dataservice/device/utd/dataplane-config` | `get_device_security_realtime` | `utd-dataplane-config` |
| Real-Time: UTD | GET | `/dataservice/device/utd/dataplane-global` | `get_device_security_realtime` | `utd-dataplane-global` |
| Real-Time: UTD | GET | `/dataservice/device/utd/dataplane-stats` | `get_device_security_realtime` | `utd-dataplane-stats` |
| Real-Time: UTD | GET | `/dataservice/device/utd/dataplane-stats-summary` | `get_device_security_realtime` | `utd-dataplane-summary` |
| Real-Time: UTD | GET | `/dataservice/device/utd/engine-instance-status` | `get_device_security_realtime` | `utd-engine-instances` |
| Real-Time: UTD | GET | `/dataservice/device/utd/engine-status` | `get_device_security_realtime` | `utd-engine-status` |
| Real-Time: UTD | GET | `/dataservice/device/utd/file-analysis-status` | `get_device_security_realtime` | `utd-file-analysis` |
| Real-Time: UTD | GET | `/dataservice/device/utd/file-reputation-status` | `get_device_security_realtime` | `utd-file-reputation` |
| Real-Time: UTD | GET | `/dataservice/device/utd/ips-update-status` | `get_device_security_realtime` | `utd-ips-update` |
| Real-Time: UTD | GET | `/dataservice/device/utd/signature/version/details` | `get_device_security_realtime` | `utd-signature-version` |
| Real-Time: UTD | GET | `/dataservice/device/utd/urlf-con-status` | `get_device_security_realtime` | `utd-urlf-connection` |
| Real-Time: UTD | GET | `/dataservice/device/utd/urlf-update-status` | `get_device_security_realtime` | `utd-urlf-update` |
| Real-Time: UTD | GET | `/dataservice/device/utd/version-status` | `get_device_security_realtime` | `utd-version` |
| Real-Time: VDSL Service | GET | `/dataservice/device/vdslService/coLineSpecificStats` | `get_device_interface_realtime` | `vdsl-co-line-stats` |
| Real-Time: VDSL Service | GET | `/dataservice/device/vdslService/coStats` | `get_device_interface_realtime` | `vdsl-co-stats` |
| Real-Time: VDSL Service | GET | `/dataservice/device/vdslService/cpeLineSpecificStats` | `get_device_interface_realtime` | `vdsl-cpe-line-stats` |
| Real-Time: VDSL Service | GET | `/dataservice/device/vdslService/cpeStats` | `get_device_interface_realtime` | `vdsl-cpe-stats` |
| Real-Time: VDSL Service | GET | `/dataservice/device/vdslService/lineBondingStats` | `get_device_interface_realtime` | `vdsl-line-bonding` |
| Real-Time: VDSL Service | GET | `/dataservice/device/vdslService/lineSpecificStats` | `get_device_interface_realtime` | `vdsl-line-stats` |
| Real-Time: VDSL Service | GET | `/dataservice/device/vdslService/vdslInfo` | `get_device_interface_realtime` | `vdsl-info` |
| Real-Time: VM | GET | `/dataservice/device/vm/nics` | `get_device_system_realtime` | `vm-nics` |
| Real-Time: VM | GET | `/dataservice/device/vm/notifications` | `get_device_system_realtime` | `vm-notifications` |
| Real-Time: VM | GET | `/dataservice/device/vm/oper/state` | `get_device_system_realtime` | `vm-oper-state` |
| Real-Time: VM | GET | `/dataservice/device/vm/state` | `get_device_system_realtime` | `vm-state` |
| Real-Time: Voice | GET | `/dataservice/device/voice/dspActive` | `get_device_interface_realtime` | `voice-dsp-active` |
| Real-Time: Voice | GET | `/dataservice/device/voice/phoneInfo` | `get_device_interface_realtime` | `voice-phones` |
| Real-Time: Voice | GET | `/dataservice/device/voice/profiles` | `get_device_interface_realtime` | `voice-dsp-profiles` |
| Real-Time: Voice | GET | `/dataservice/device/voice/sccpCcmGroups` | `get_device_interface_realtime` | `voice-sccp-groups` |
| Real-Time: Voice | GET | `/dataservice/device/voice/sccpConnections` | `get_device_interface_realtime` | `voice-sccp-connections` |
| Real-Time: Voice | GET | `/dataservice/device/voice/voiceCalls` | `get_device_interface_realtime` | `voice-calls` |
| Real-Time: Voice | GET | `/dataservice/device/voice/voipCalls` | `get_device_interface_realtime` | `voip-calls` |
| Real-Time: Voice | GET | `/dataservice/device/voiceisdninfo/isdnstatus` | `get_device_interface_realtime` | `voice-isdn-status` |
| Real-Time: Voice | GET | `/dataservice/device/voicet1e1controllerinfo/current15minstats` | `get_device_interface_realtime` | `voice-t1e1-15min` |
| Real-Time: Voice | GET | `/dataservice/device/voicet1e1controllerinfo/totalstats` | `get_device_interface_realtime` | `voice-t1e1-total` |
| Real-Time: VRRP | GET | `/dataservice/device/vrrp` | `get_device_interface_realtime` | `vrrp` |
| Real-Time: Wireless | GET | `/dataservice/device/wireless/client` | `get_device_interface_realtime` | `wireless-clients` |
| Real-Time: Wireless | GET | `/dataservice/device/wireless/radio` | `get_device_interface_realtime` | `wireless-radios` |
| Real-Time: Wireless | GET | `/dataservice/device/wireless/ssid` | `get_device_interface_realtime` | `wireless-ssids` |
| Real-Time: Wireless | GET | `/dataservice/device/wireless/status` | `get_device_interface_realtime` | `wireless-status` |
| Real-Time: WLAN | GET | `/dataservice/device/wlan/clients` | `get_device_interface_realtime` | `wlan-clients` |
| Real-Time: WLAN | GET | `/dataservice/device/wlan/interfaces` | `get_device_interface_realtime` | `wlan-interfaces` |
| Real-Time: WLAN | GET | `/dataservice/device/wlan/radios` | `get_device_interface_realtime` | `wlan-radios` |
| Real-Time: WLAN | GET | `/dataservice/device/wlan/radius` | `get_device_interface_realtime` | `wlan-radius` |
| Troubleshooting: Device Connectivity | GET | `/dataservice/device/tools/admintech/supportedfeatures/{deviceModel}/{deviceIP}/{personality}` | `get_monitoring_info` | `admin-tech-features` |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/admintechlist` | `get_monitoring_info` | `admin-techs-on-device` |
| Troubleshooting: Device Connectivity | GET | `/dataservice/device/tools/admintechs` | `get_monitoring_info` | `admin-techs` |
| Troubleshooting: Device Connectivity | GET | `/dataservice/device/tools/admintechs/inprogress` | `get_monitoring_info` | `admin-techs-in-progress` |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/nping/{deviceIP}` | `run_device_diagnostic` | `nping` |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/ping/{deviceIP}` | `run_device_diagnostic` | `ping` |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/servicepath/{deviceIP}` | `run_device_diagnostic` | `service-path` |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/traceroute/{deviceIP}` | `run_device_diagnostic` | `traceroute` |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/tunnelpath/{deviceIP}` | `run_device_diagnostic` | `tunnel-path` |
| Troubleshooting: Device Connectivity | GET | `/dataservice/troubleshooting/control/{uuid}` | `get_monitoring_info` | `control-troubleshooting` |
| Troubleshooting: Device Connectivity | GET | `/dataservice/troubleshooting/devicebringup` | `get_monitoring_info` | `device-bringup` |
| Troubleshooting: Device Group | GET | `/dataservice/group` | `get_monitoring_info` | `device-groups` |
| Troubleshooting: Device Group | GET | `/dataservice/group/device` | `get_monitoring_info` | `device-groups-at-site` |
| Troubleshooting: Device Group | GET | `/dataservice/group/devices` | `get_monitoring_info` | `device-group-devices` |
| Troubleshooting: Device Group | GET | `/dataservice/group/map/devices` | `get_monitoring_info` | `device-group-map` |
| Troubleshooting: Device Group | GET | `/dataservice/group/map/devices/links` | `get_monitoring_info` | `device-group-map-links` |
| Troubleshooting: Diagnostics | GET | `/dataservice/statistics/speedtest` | `query_statistics` | `speedtest / raw` |
| Troubleshooting: Diagnostics | POST | `/dataservice/statistics/speedtest` | `query_statistics` | `speedtest / raw` |
| Troubleshooting: Diagnostics | GET | `/dataservice/statistics/speedtest/aggregation` | `query_statistics` | `speedtest / aggregation` |
| Troubleshooting: Diagnostics | POST | `/dataservice/statistics/speedtest/aggregation` | `query_statistics` | `speedtest / aggregation` |
| Troubleshooting: Diagnostics | GET | `/dataservice/statistics/speedtest/doccount` | `query_statistics` | `speedtest / doccount` |
| Troubleshooting: Diagnostics | POST | `/dataservice/statistics/speedtest/doccount` | `query_statistics` | `speedtest / doccount` |
| Troubleshooting: Diagnostics | GET | `/dataservice/statistics/speedtest/fields` | `query_statistics` | `speedtest / fields` |
| Troubleshooting: Diagnostics | GET | `/dataservice/statistics/speedtest/page` | `query_statistics` | `speedtest / page` |
| Troubleshooting: Diagnostics | POST | `/dataservice/statistics/speedtest/page` | `query_statistics` | `speedtest / page` |
| Troubleshooting: Diagnostics | GET | `/dataservice/statistics/speedtest/query/fields` | `query_statistics` | `speedtest / query-fields` |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/capture/vnicsInfo/{vnfId}` | `get_monitoring_info` | `capture-vnic-info` |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/log/sessions` | `get_monitoring_info` | `log-sessions` |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/log/type` | `get_monitoring_info` | `log-types` |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/speed/interface/bandwidth` | `get_monitoring_info` | `speed-test-bandwidth` |
| Troubleshooting: Network Wide Path Insight | GET | `/dataservice/stream/device/nwpi/tasks/{taskId}/traces` | `get_monitoring_info` | `nwpi-task-traces` |
| Troubleshooting: Network Wide Path Insight | GET | `/dataservice/stream/device/nwpi/tasks/taskHistory` | `get_monitoring_info` | `nwpi-task-history` |
| Troubleshooting: Network Wide Path Insight | GET | `/dataservice/stream/device/nwpi/traceHistory` | `get_monitoring_info` | `nwpi-trace-history` |

</details>

<details><summary>Operations served by earlier tools</summary>

| Category | Method | Endpoint | Tool |
|---|---|---|---|
| Monitoring: Alarms Details | GET | `/dataservice/alarms` | `list_alarms` |
| Monitoring: Cedge Cflowd | GET | `/dataservice/device/cedgecflowd/app-fwd-cflowd-v6-flows` | `get_ipv6_status` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/flows` | `get_cflowd_flows` |
| Monitoring: Cflowd | GET | `/dataservice/device/cflowd/statistics` | `get_cflowd_statistics` |
| Monitoring: Device Details | GET | `/dataservice/device` | `list_devices, get_device_details` |
| Monitoring: Device Details | GET | `/dataservice/device/reachable` | `list_reachable_devices` |
| Monitoring: Device Details | GET | `/dataservice/device/tloc` | `get_device_tloc` |
| Monitoring: Device Details | GET | `/dataservice/device/vedgeinventory/detail` | `list_vedge_inventory` |
| Monitoring: Health | GET | `/dataservice/health/devices` | `get_fabric_health` |
| Real-Time: App Logs | GET | `/dataservice/device/app/log/flow-count` | `get_app_log_flow_count` |
| Real-Time: App Logs | GET | `/dataservice/device/app/log/flows` | `get_app_log_flows` |
| Real-Time: Application-Aware Route | GET | `/dataservice/device/app-route/sla-class` | `get_app_route_sla_class` |
| Real-Time: Application-Aware Route | GET | `/dataservice/device/app-route/statistics` | `get_app_route_statistics` |
| Real-Time: ARP | GET | `/dataservice/device/arp` | `get_device_arp` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/sessions` | `get_bfd_sessions` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/summary` | `get_bfd_summary` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/synced/sessions` | `get_bfd_sessions` |
| Real-Time: BFD | GET | `/dataservice/device/bfd/tloc` | `get_bfd_tloc` |
| Real-Time: BGP | GET | `/dataservice/device/bgp/neighbors` | `get_bgp_neighbors` |
| Real-Time: BGP | GET | `/dataservice/device/bgp/routes` | `get_bgp_routes` |
| Real-Time: BGP | GET | `/dataservice/device/bgp/summary` | `get_bgp_summary` |
| Real-Time: Bridge | GET | `/dataservice/device/bridge/table` | `get_bridge_table` |
| Real-Time: Device | GET | `/dataservice/device/ipv6/nd6` | `get_ipv6_status` |
| Real-Time: Device Control | GET | `/dataservice/device/control/affinity/config` | `get_control_affinity` |
| Real-Time: Device Control | GET | `/dataservice/device/control/affinity/status` | `get_control_affinity` |
| Real-Time: Device Control | GET | `/dataservice/device/control/connections` | `get_control_connections` |
| Real-Time: Device Control | GET | `/dataservice/device/control/connectionshistory` | `get_control_connections_history` |
| Real-Time: Device Control | GET | `/dataservice/device/control/count` | `get_control_count` |
| Real-Time: Device Control | GET | `/dataservice/device/control/links` | `get_control_links` |
| Real-Time: Device Control | GET | `/dataservice/device/control/localproperties` | `get_control_local_properties` |
| Real-Time: Device Control | GET | `/dataservice/device/control/networksummary` | `get_control_network_summary` |
| Real-Time: Device Control | GET | `/dataservice/device/control/statistics` | `get_control_statistics` |
| Real-Time: Device Control | GET | `/dataservice/device/control/status` | `get_control_status` |
| Real-Time: Device Control | GET | `/dataservice/device/control/summary` | `get_control_summary` |
| Real-Time: Device Control | GET | `/dataservice/device/control/synced/connections` | `get_control_connections` |
| Real-Time: Device Control | GET | `/dataservice/device/control/synced/localproperties` | `get_control_local_properties` |
| Real-Time: Device Control | GET | `/dataservice/device/control/synced/waninterface` | `get_control_wan_interfaces` |
| Real-Time: Device Control | GET | `/dataservice/device/control/validdevices` | `get_control_valid_devices` |
| Real-Time: Device Control | GET | `/dataservice/device/control/validvmanageid` | `get_control_valid_devices` |
| Real-Time: Device Control | GET | `/dataservice/device/control/validvsmarts` | `get_control_valid_devices` |
| Real-Time: Device Control | GET | `/dataservice/device/control/waninterface` | `get_control_wan_interfaces` |
| Real-Time: DHCP | GET | `/dataservice/device/dhcpv6/interface` | `get_ipv6_status` |
| Real-Time: EIGRP | GET | `/dataservice/device/eigrp/interface` | `get_eigrp_interfaces` |
| Real-Time: EIGRP | GET | `/dataservice/device/eigrp/route` | `get_eigrp_routes` |
| Real-Time: EIGRP | GET | `/dataservice/device/eigrp/topology` | `get_eigrp_topology` |
| Real-Time: IGMP | GET | `/dataservice/device/igmp/groups` | `get_igmp_status` |
| Real-Time: IGMP | GET | `/dataservice/device/igmp/interface` | `get_igmp_status` |
| Real-Time: IGMP | GET | `/dataservice/device/igmp/statistics` | `get_igmp_status` |
| Real-Time: IGMP | GET | `/dataservice/device/igmp/summary` | `get_igmp_status` |
| Real-Time: Interface | GET | `/dataservice/device/interface` | `get_device_interfaces` |
| Real-Time: Interface | GET | `/dataservice/device/interface/ipv6Stats` | `get_ipv6_status` |
| Real-Time: Interface | GET | `/dataservice/device/interface/synced` | `get_device_interfaces` |
| Real-Time: IP | GET | `/dataservice/device/ip/ipRoutes` | `get_ipv6_status` |
| Real-Time: IP | GET | `/dataservice/device/ip/mfiboil` | `get_mfib` |
| Real-Time: IP | GET | `/dataservice/device/ip/mfibstats` | `get_mfib` |
| Real-Time: IP | GET | `/dataservice/device/ip/mfibsummary` | `get_mfib` |
| Real-Time: IP | GET | `/dataservice/device/ip/nat64/translation` | `get_ipv6_status` |
| Real-Time: IPv6 FIB | GET | `/dataservice/device/ip/v6fib` | `get_ipv6_status` |
| Real-Time: IPv6 Neighbours | GET | `/dataservice/device/ndv6` | `get_ipv6_status` |
| Real-Time: Multicast | GET | `/dataservice/device/multicast/replicator` | `get_multicast_status` |
| Real-Time: Multicast | GET | `/dataservice/device/multicast/rpf` | `get_multicast_status` |
| Real-Time: Multicast | GET | `/dataservice/device/multicast/topology` | `get_multicast_status` |
| Real-Time: Multicast | GET | `/dataservice/device/multicast/tunnel` | `get_multicast_status` |
| Real-Time: OMP | GET | `/dataservice/device/omp/cloudx` | `get_omp_cloudx` |
| Real-Time: OMP | GET | `/dataservice/device/omp/links` | `get_omp_links` |
| Real-Time: OMP | GET | `/dataservice/device/omp/mcastautodiscoveradvt` | `get_omp_multicast` |
| Real-Time: OMP | GET | `/dataservice/device/omp/mcastautodiscoverrecv` | `get_omp_multicast` |
| Real-Time: OMP | GET | `/dataservice/device/omp/mcastroutesadvt` | `get_omp_multicast` |
| Real-Time: OMP | GET | `/dataservice/device/omp/mcastroutesrecv` | `get_omp_multicast` |
| Real-Time: OMP | GET | `/dataservice/device/omp/peers` | `get_omp_peers` |
| Real-Time: OMP | GET | `/dataservice/device/omp/routes/advertised` | `get_omp_routes` |
| Real-Time: OMP | GET | `/dataservice/device/omp/routes/advertised/ompIpv6` | `get_omp_routes` |
| Real-Time: OMP | GET | `/dataservice/device/omp/routes/received` | `get_omp_routes` |
| Real-Time: OMP | GET | `/dataservice/device/omp/routes/received/ompIpv6` | `get_omp_routes` |
| Real-Time: OMP | GET | `/dataservice/device/omp/services` | `get_omp_services` |
| Real-Time: OMP | GET | `/dataservice/device/omp/status` | `get_omp_status` |
| Real-Time: OMP | GET | `/dataservice/device/omp/summary` | `get_omp_summary` |
| Real-Time: OMP | GET | `/dataservice/device/omp/synced/peers` | `get_omp_peers` |
| Real-Time: OMP | GET | `/dataservice/device/omp/tlocs/advertised` | `get_omp_tlocs` |
| Real-Time: OMP | GET | `/dataservice/device/omp/tlocs/received` | `get_omp_tlocs` |
| Real-Time: Orchestrator | GET | `/dataservice/device/orchestrator/connections` | `get_validator_connections` |
| Real-Time: Orchestrator | GET | `/dataservice/device/orchestrator/connectionshistory` | `get_validator_connections` |
| Real-Time: Orchestrator | GET | `/dataservice/device/orchestrator/localproperties` | `get_validator_local_properties` |
| Real-Time: Orchestrator | GET | `/dataservice/device/orchestrator/proxymapping` | `get_validator_proxy_mapping` |
| Real-Time: Orchestrator | GET | `/dataservice/device/orchestrator/statistics` | `get_validator_statistics` |
| Real-Time: Orchestrator | GET | `/dataservice/device/orchestrator/summary` | `get_validator_summary` |
| Real-Time: Orchestrator | GET | `/dataservice/device/orchestrator/validvedges` | `get_validator_valid_devices` |
| Real-Time: Orchestrator | GET | `/dataservice/device/orchestrator/validvmanageid` | `get_validator_valid_devices` |
| Real-Time: Orchestrator | GET | `/dataservice/device/orchestrator/validvsmarts` | `get_validator_valid_devices` |
| Real-Time: OSPF | GET | `/dataservice/device/ospf/database` | `get_ospf_database` |
| Real-Time: OSPF | GET | `/dataservice/device/ospf/databaseexternal` | `get_ospf_database` |
| Real-Time: OSPF | GET | `/dataservice/device/ospf/databasesummary` | `get_ospf_database` |
| Real-Time: OSPF | GET | `/dataservice/device/ospf/interface` | `get_ospf_interfaces` |
| Real-Time: OSPF | GET | `/dataservice/device/ospf/neighbor` | `get_ospf_neighbors` |
| Real-Time: OSPF | GET | `/dataservice/device/ospf/process` | `get_ospf_process` |
| Real-Time: OSPF | GET | `/dataservice/device/ospf/routes` | `get_ospf_routes` |
| Real-Time: OSPF | GET | `/dataservice/device/ospf/v3interface` | `get_ospf_interfaces` |
| Real-Time: OSPF | GET | `/dataservice/device/ospf/v3neighbor` | `get_ospf_neighbors` |
| Real-Time: PIM | GET | `/dataservice/device/pim/interface` | `get_pim_status` |
| Real-Time: PIM | GET | `/dataservice/device/pim/neighbor` | `get_pim_status` |
| Real-Time: PIM | GET | `/dataservice/device/pim/rp-mapping` | `get_pim_status` |
| Real-Time: PIM | GET | `/dataservice/device/pim/statistics` | `get_pim_status` |
| Real-Time: Policy | GET | `/dataservice/device/policy/ipv6/accesslistassociations` | `get_ipv6_policy_status` |
| Real-Time: Policy | GET | `/dataservice/device/policy/ipv6/accesslistcounters` | `get_ipv6_policy_status` |
| Real-Time: Policy | GET | `/dataservice/device/policy/ipv6/accesslistnames` | `get_ipv6_policy_status` |
| Real-Time: Policy | GET | `/dataservice/device/policy/ipv6/accesslistpolicers` | `get_ipv6_policy_status` |
| Real-Time: SDWAN Statistics | GET | `/dataservice/device/sdwan-stats` | `get_sdwan_stats` |
| Real-Time: System | GET | `/dataservice/device/system/status` | `get_system_status` |
| Real-Time: System | GET | `/dataservice/device/system/synced/status` | `get_system_status` |
| Real-Time: Trustsec | GET | `/dataservice/device/roleBasedIpv6Counters` | `get_ipv6_policy_status` |
| Real-Time: Trustsec | GET | `/dataservice/device/roleBasedIpv6Permissions` | `get_ipv6_policy_status` |
| Real-Time: VPN | GET | `/dataservice/device/vpn` | `get_device_vpn` |

</details>

<details><summary>Deprecated operations (not implemented)</summary>

| Category | Method | Endpoint | Operation | Replacement |
|---|---|---|---|---|
| Monitoring: BFD | GET | `/dataservice/statistics/bfd` | getStatDataRawData_MonitoringBfd_1503 | None named by Cisco. Closest supported: get_bfd_sessions / get_fabric_bfd_status (real time), query_statistics dataset approute |
| Monitoring: BFD | POST | `/dataservice/statistics/bfd` | getStatsRawData_MonitoringBfd_1504 | None named by Cisco. Closest supported: get_bfd_sessions / get_fabric_bfd_status (real time), query_statistics dataset approute |
| Monitoring: BFD | GET | `/dataservice/statistics/bfd/aggregation` | getAggregationDataByQuery_MonitoringBfd_2703 | None named by Cisco. Closest supported: get_bfd_sessions / get_fabric_bfd_status (real time), query_statistics dataset approute |
| Monitoring: BFD | POST | `/dataservice/statistics/bfd/aggregation` | getPostAggregationDataByQuery_MonitoringBfd_2704 | None named by Cisco. Closest supported: get_bfd_sessions / get_fabric_bfd_status (real time), query_statistics dataset approute |
| Monitoring: BFD | GET | `/dataservice/statistics/bfd/csv` | getStatDataRawDataAsCSV_MonitoringBfd_1903 | None named by Cisco. Closest supported: get_bfd_sessions / get_fabric_bfd_status (real time), query_statistics dataset approute |
| Monitoring: BFD | GET | `/dataservice/statistics/bfd/doccount` | getCount_MonitoringBfd_2403 | None named by Cisco. Closest supported: get_bfd_sessions / get_fabric_bfd_status (real time), query_statistics dataset approute |
| Monitoring: BFD | POST | `/dataservice/statistics/bfd/doccount` | getCountPost_MonitoringBfd_2404 | None named by Cisco. Closest supported: get_bfd_sessions / get_fabric_bfd_status (real time), query_statistics dataset approute |
| Monitoring: BFD | GET | `/dataservice/statistics/bfd/fields` | getStatDataFields_MonitoringBfd_2203 | None named by Cisco. Closest supported: get_bfd_sessions / get_fabric_bfd_status (real time), query_statistics dataset approute |
| Monitoring: BFD | GET | `/dataservice/statistics/bfd/page` | getStatsPaginationRawData_MonitoringBfd_2003 | None named by Cisco. Closest supported: get_bfd_sessions / get_fabric_bfd_status (real time), query_statistics dataset approute |
| Monitoring: BFD | POST | `/dataservice/statistics/bfd/page` | getPostStatsPaginationRawData_MonitoringBfd_2004 | None named by Cisco. Closest supported: get_bfd_sessions / get_fabric_bfd_status (real time), query_statistics dataset approute |
| Monitoring: BFD | GET | `/dataservice/statistics/bfd/query/fields` | getStatQueryFields_MonitoringBfd_2803 | None named by Cisco. Closest supported: get_bfd_sessions / get_fabric_bfd_status (real time), query_statistics dataset approute |
| Monitoring: Cflowd | GET | `/dataservice/statistics/cflowd` | getStatDataRawData_MonitoringCflowd_1803 | None named by Cisco. Closest supported: query_statistics dataset flowlog, get_cflowd_flows |
| Monitoring: Cflowd | POST | `/dataservice/statistics/cflowd` | getStatsRawData_MonitoringCflowd_1804 | None named by Cisco. Closest supported: query_statistics dataset flowlog, get_cflowd_flows |
| Monitoring: Cflowd | GET | `/dataservice/statistics/cflowd/aggregation` | getAggregationDataByQuery_MonitoringCflowd_3003 | None named by Cisco. Closest supported: query_statistics dataset flowlog, get_cflowd_flows |
| Monitoring: Cflowd | POST | `/dataservice/statistics/cflowd/aggregation` | getPostAggregationDataByQuery_MonitoringCflowd_3004 | None named by Cisco. Closest supported: query_statistics dataset flowlog, get_cflowd_flows |
| Monitoring: Cflowd | GET | `/dataservice/statistics/cflowd/csv` | getStatDataRawDataAsCSV_MonitoringCflowd_2203 | None named by Cisco. Closest supported: query_statistics dataset flowlog, get_cflowd_flows |
| Monitoring: Cflowd | GET | `/dataservice/statistics/cflowd/doccount` | getCount_MonitoringCflowd_2703 | None named by Cisco. Closest supported: query_statistics dataset flowlog, get_cflowd_flows |
| Monitoring: Cflowd | POST | `/dataservice/statistics/cflowd/doccount` | getCountPost_MonitoringCflowd_2704 | None named by Cisco. Closest supported: query_statistics dataset flowlog, get_cflowd_flows |
| Monitoring: Cflowd | GET | `/dataservice/statistics/cflowd/fields` | getStatDataFields_MonitoringCflowd_2503 | None named by Cisco. Closest supported: query_statistics dataset flowlog, get_cflowd_flows |
| Monitoring: Cflowd | GET | `/dataservice/statistics/cflowd/page` | getStatsPaginationRawData_MonitoringCflowd_2303 | None named by Cisco. Closest supported: query_statistics dataset flowlog, get_cflowd_flows |
| Monitoring: Cflowd | POST | `/dataservice/statistics/cflowd/page` | getPostStatsPaginationRawData_MonitoringCflowd_2304 | None named by Cisco. Closest supported: query_statistics dataset flowlog, get_cflowd_flows |
| Monitoring: Cflowd | GET | `/dataservice/statistics/cflowd/query/fields` | getStatQueryFields_MonitoringCflowd_3103 | None named by Cisco. Closest supported: query_statistics dataset flowlog, get_cflowd_flows |
| Monitoring: Device Details | GET | `/dataservice/device/config/html` | getDeviceRunningConfigHTML | None named by Cisco. Same data as text: GET /device/config (excluded here: holds secrets) |
| Monitoring: Device Statistics | GET | `/dataservice/statistics/device` | getStatDataRawData_MonitoringDeviceStatistics_1803 | None named by Cisco. Closest supported: query_statistics dataset system |
| Monitoring: Device Statistics | POST | `/dataservice/statistics/device` | getStatsRawData_MonitoringDeviceStatistics_1804 | None named by Cisco. Closest supported: query_statistics dataset system |
| Monitoring: Device Statistics | GET | `/dataservice/statistics/device/aggregation` | getAggregationDataByQuery_MonitoringDeviceStatistics_3003 | None named by Cisco. Closest supported: query_statistics dataset system |
| Monitoring: Device Statistics | POST | `/dataservice/statistics/device/aggregation` | getPostAggregationDataByQuery_MonitoringDeviceStatistics_3004 | None named by Cisco. Closest supported: query_statistics dataset system |
| Monitoring: Device Statistics | GET | `/dataservice/statistics/device/csv` | getStatDataRawDataAsCSV_MonitoringDeviceStatistics_2203 | None named by Cisco. Closest supported: query_statistics dataset system |
| Monitoring: Device Statistics | GET | `/dataservice/statistics/device/doccount` | getCount_MonitoringDeviceStatistics_2703 | None named by Cisco. Closest supported: query_statistics dataset system |
| Monitoring: Device Statistics | POST | `/dataservice/statistics/device/doccount` | getCountPost_MonitoringDeviceStatistics_2704 | None named by Cisco. Closest supported: query_statistics dataset system |
| Monitoring: Device Statistics | GET | `/dataservice/statistics/device/fields` | getStatDataFields_MonitoringDeviceStatistics_2503 | None named by Cisco. Closest supported: query_statistics dataset system |
| Monitoring: Device Statistics | GET | `/dataservice/statistics/device/page` | getStatsPaginationRawData_MonitoringDeviceStatistics_2303 | None named by Cisco. Closest supported: query_statistics dataset system |
| Monitoring: Device Statistics | POST | `/dataservice/statistics/device/page` | getPostStatsPaginationRawData_MonitoringDeviceStatistics_2304 | None named by Cisco. Closest supported: query_statistics dataset system |
| Monitoring: Device Statistics | GET | `/dataservice/statistics/device/query/fields` | getStatQueryFields_MonitoringDeviceStatistics_3103 | None named by Cisco. Closest supported: query_statistics dataset system |
| Monitoring: SecureX Integration | GET | `/dataservice/accesstoken/{regionBaseUri}/{clientId}` | getSecureXAccessToken | None named by Cisco |
| Monitoring: SecureX Integration | POST | `/dataservice/device_authorization/{regionBaseUri}/{clientId}` | deviceAuthorization | None named by Cisco |
| Monitoring: SecureX Integration | GET | `/dataservice/refreshtoken/{regionBaseUri}/{clientId}` | getSecureXRefreshToken | None named by Cisco |
| Monitoring: SecureX Integration | POST | `/dataservice/token/{regionBaseUri}/{clientId}` | token | None named by Cisco |
| Monitoring: System Status Stats | GET | `/dataservice/statistics/system/stats` | getStatDataRawData_MonitoringSystemStatusStats_2403 | None named by Cisco. Closest supported: query_statistics dataset system (/statistics/system) |
| Monitoring: System Status Stats | POST | `/dataservice/statistics/system/stats` | getStatsRawData_MonitoringSystemStatusStats_2404 | None named by Cisco. Closest supported: query_statistics dataset system (/statistics/system) |
| Monitoring: System Status Stats | GET | `/dataservice/statistics/system/stats/aggregation` | getAggregationDataByQuery_MonitoringSystemStatusStats_3603 | None named by Cisco. Closest supported: query_statistics dataset system (/statistics/system) |
| Monitoring: System Status Stats | POST | `/dataservice/statistics/system/stats/aggregation` | getPostAggregationDataByQuery_MonitoringSystemStatusStats_3604 | None named by Cisco. Closest supported: query_statistics dataset system (/statistics/system) |
| Monitoring: System Status Stats | GET | `/dataservice/statistics/system/stats/csv` | getStatDataRawDataAsCSV_MonitoringSystemStatusStats_2803 | None named by Cisco. Closest supported: query_statistics dataset system (/statistics/system) |
| Monitoring: System Status Stats | GET | `/dataservice/statistics/system/stats/doccount` | getCount_MonitoringSystemStatusStats_3303 | None named by Cisco. Closest supported: query_statistics dataset system (/statistics/system) |
| Monitoring: System Status Stats | POST | `/dataservice/statistics/system/stats/doccount` | getCountPost_MonitoringSystemStatusStats_3304 | None named by Cisco. Closest supported: query_statistics dataset system (/statistics/system) |
| Monitoring: System Status Stats | GET | `/dataservice/statistics/system/stats/fields` | getStatDataFields_MonitoringSystemStatusStats_3103 | None named by Cisco. Closest supported: query_statistics dataset system (/statistics/system) |
| Monitoring: System Status Stats | GET | `/dataservice/statistics/system/stats/page` | getStatsPaginationRawData_MonitoringSystemStatusStats_2903 | None named by Cisco. Closest supported: query_statistics dataset system (/statistics/system) |
| Monitoring: System Status Stats | POST | `/dataservice/statistics/system/stats/page` | getPostStatsPaginationRawData_MonitoringSystemStatusStats_2904 | None named by Cisco. Closest supported: query_statistics dataset system (/statistics/system) |
| Monitoring: System Status Stats | GET | `/dataservice/statistics/system/stats/query/fields` | getStatQueryFields_MonitoringSystemStatusStats_3703 | None named by Cisco. Closest supported: query_statistics dataset system (/statistics/system) |
| Real-Time: DPI | GET | `/dataservice/device/dpi/qosmos/applications` | getQosmosApplicationList | None named by Cisco. Closest supported: get_device_dataplane_realtime view dpi-qosmos-static-applications |
| Troubleshooting: UMTS | GET | `/dataservice/stream/device/umts/statistics/{deviceUUID}/{eventType}` | getUMTSData | None named by Cisco |

</details>

<details><summary>Other operations without a dedicated view</summary>

| Category | Method | Endpoint | Status | Reason |
|---|---|---|---|---|
| File based RealTime Data Collection - Device notification - File generation status | POST | `/dataservice/device/file-based/data-collection/file-generation-status` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| File based RealTime Data Collection - Download Generated File | GET | `/dataservice/device/file-based/data-collection/download/{requestUUID}` | Excluded read | File download (binary content); not usable as an MCP JSON result |
| File based RealTime Data Collection - Initiate File Generation | POST | `/dataservice/device/file-based/data-collection/initiate-file-generation` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/clear` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/disabled` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/dump` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/link-state-alarm` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/markallasviewed` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/markviewed` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/purgefrequency` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/reset` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Details | GET | `/dataservice/alarms/restart` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/starttracking/{testName}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Details | POST | `/dataservice/alarms/stoptracking/{testName}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Notification | POST | `/dataservice/notifications/rule` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Notification | PUT | `/dataservice/notifications/rule` | State-changing | PUT changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Notification | POST | `/dataservice/notifications/rule/{type}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Notification | PUT | `/dataservice/notifications/rule/{type}` | State-changing | PUT changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Alarms Notification | DELETE | `/dataservice/notifications/rules` | State-changing | DELETE changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphosting/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: App Hosting | GET | `/dataservice/statistics/apphostinginterface/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Application Aware Routing | GET | `/dataservice/statistics/approute/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: ART | GET | `/dataservice/statistics/art/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgeinterface/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Bridge | GET | `/dataservice/statistics/bridgemac/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: CDP | POST | `/dataservice/device/cdp/neighbors` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Cellular-EIOLTE | GET | `/dataservice/statistics/eiolte/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: CloudExpress | GET | `/dataservice/statistics/cloudx/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Device Details | POST | `/dataservice/device/blockSync` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Device Details | GET | `/dataservice/device/config` | Excluded read | Returns device configuration text, which can hold passwords and keys; preview_config_group_device_config (view existing) returns a masked running config |
| Monitoring: Device Details | POST | `/dataservice/device/enableSDAVC/{deviceIP}/{enable}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Device Details | POST | `/dataservice/device/syncall/memorydb` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Device Details | POST | `/dataservice/device/tier` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Device Details | DELETE | `/dataservice/device/tier/{tierName}` | State-changing | DELETE changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Device Details | DELETE | `/dataservice/device/unreachable/{deviceIP}` | State-changing | DELETE changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Device Details | POST | `/dataservice/v1/device/analyzeCliConfig` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Device Details | GET | `/dataservice/v1/device/runningIosCliConfig/{deviceUUID}` | Excluded read | Returns device configuration text, which can hold passwords and keys; preview_config_group_device_config (view existing) returns a masked running config |
| Monitoring: Device Details | GET | `/dataservice/v1/device/unsupportedCliConfig/{deviceUUID}` | Excluded read | Returns device configuration text, which can hold passwords and keys; preview_config_group_device_config (view existing) returns a masked running config |
| Monitoring: DPI | GET | `/dataservice/statistics/dpi/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: DPI - On-demand troubleshooting | POST | `/dataservice/statistics/on-demand/queue` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: DPI - On-demand troubleshooting | DELETE | `/dataservice/statistics/on-demand/queue/{entryId}` | State-changing | DELETE changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: DPI - On-demand troubleshooting | PUT | `/dataservice/statistics/on-demand/queue/{entryId}` | State-changing | PUT changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Endpoint Tracker Status | GET | `/dataservice/statistics/endpointTracker/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Events | GET | `/dataservice/event/enable/fileprocess` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Flowlog | GET | `/dataservice/statistics/flowlog/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Interface Statistics | GET | `/dataservice/statistics/interface/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: IPsAlert | GET | `/dataservice/statistics/ipsalert/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: LLDP | POST | `/dataservice/device/lldp/neighbors` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/ctg/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: PPL | GET | `/dataservice/statistics/ppl/reordering/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Qfp | GET | `/dataservice/statistics/qfp/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Qfp Drop Statistics | GET | `/dataservice/statistics/qfpdrop/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: QoS | GET | `/dataservice/statistics/qos/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Security Unified Logging Connection Events | GET | `/dataservice/statistics/sul/connections/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: SiteHealth Monitor | GET | `/dataservice/statistics/sitehealth/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Stats Download | GET | `/dataservice/statistics/download/{processType}/file/{token}/{fileName}` | Unsupported over MCP | Issues or exposes tokens, passwords, credentials or bootstrap secrets |
| Monitoring: Stats Download | POST | `/dataservice/statistics/download/{processType}/filelist` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Stats Processing | GET | `/dataservice/statistics/collect` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Stats Processing | GET | `/dataservice/statistics/collection/reset/{processQueue}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Stats Processing | GET | `/dataservice/statistics/demomode` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Stats Processing | GET | `/dataservice/statistics/process` | Excluded read | processStatisticsData ("Process stats data") runs statistics processing on the Manager; not a monitoring read |
| Monitoring: Status | PUT | `/dataservice/statistics/settings/disable/devicelist/{indexName}` | State-changing | PUT changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Status | PUT | `/dataservice/statistics/settings/status` | State-changing | PUT changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Monitoring: Temperature Statistics | GET | `/dataservice/statistics/temperature/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Tunnel Health | GET | `/dataservice/statistics/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Umbrella | GET | `/dataservice/statistics/umbrella/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Umbrella Patterns | GET | `/dataservice/statistics/fwall/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: URL Filtering | GET | `/dataservice/statistics/urlf/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: VNF Interface Statistics | GET | `/dataservice/statistics/vnfstatistics/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Monitoring: Wlan Client Info | GET | `/dataservice/statistics/wlanclientinfo/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Real-Time: Device System Stats | GET | `/dataservice/statistics/system/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Real-Time: Interface | GET | `/dataservice/device/interface/config` | Excluded read | Returns device configuration text, which can hold passwords and keys; preview_config_group_device_config (view existing) returns a masked running config |
| Troubleshooting MRE - Workflow | GET | `/dataservice/troubleshooting/mre/workflow/{operation}/{executionId}` | State-changing | GET documented as an action (changes vManage or device state); call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting MRE - Workflow | POST | `/dataservice/troubleshooting/mre/workflow/{workflowType}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/admintech` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | DELETE | `/dataservice/device/tools/admintech/{requestID}` | State-changing | DELETE changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/admintech/copy` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/admintech/delayed/cancel` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | DELETE | `/dataservice/device/tools/admintech/delete` | State-changing | DELETE changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | GET | `/dataservice/device/tools/admintech/download/{filename}` | Excluded read | File download (binary content); not usable as an MCP JSON result |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/admintech/force/generate` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/admintechs/upload` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/factoryreset` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/porthopcolor/{deviceIP}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/reset/interface/{deviceIP}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/reset/profile` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Device Connectivity | POST | `/dataservice/device/tools/resetuser/{deviceIP}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/statistics/speedtest/csv` | Excluded read | CSV export of the JSON raw-data operation (use query_statistics, operation raw or page) |
| Troubleshooting: Diagnostics | POST | `/dataservice/stream/device/capture` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | POST | `/dataservice/stream/device/capture/{deviceUUID}/{sessionId}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/capture/disable/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/capture/download/{sessionId}` | Excluded read | Reads a streaming troubleshooting session (packet capture, debug log, speed test, DM log) that only a state-changing operation can start |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/capture/forcedisbale/{sessionId}` | State-changing | GET documented as an action (changes vManage or device state); call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/capture/start/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/capture/status/{sessionId}` | Excluded read | Reads a streaming troubleshooting session (packet capture, debug log, speed test, DM log) that only a state-changing operation can start |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/capture/stop/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | POST | `/dataservice/stream/device/log` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | POST | `/dataservice/stream/device/log/{logType}/{deviceUUID}/{sessionId}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/log/{sessionId}` | Excluded read | Reads a streaming troubleshooting session (packet capture, debug log, speed test, DM log) that only a state-changing operation can start |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/log/disable/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/log/download/{sessionId}` | Excluded read | Reads a streaming troubleshooting session (packet capture, debug log, speed test, DM log) that only a state-changing operation can start |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/log/renew/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | POST | `/dataservice/stream/device/log/search/{sessionId}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/log/sessions/clear/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | POST | `/dataservice/stream/device/speed` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | POST | `/dataservice/stream/device/speed/{deviceUUID}/{sessionId}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/speed/{sessionId}` | Excluded read | Reads a streaming troubleshooting session (packet capture, debug log, speed test, DM log) that only a state-changing operation can start |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/speed/disable/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/speed/start/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/speed/status/{sessionId}` | Excluded read | Reads a streaming troubleshooting session (packet capture, debug log, speed test, DM log) that only a state-changing operation can start |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/device/speed/stop/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | POST | `/dataservice/stream/device/status/{deviceUUID}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | POST | `/dataservice/stream/dmlog` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | POST | `/dataservice/stream/dmlog/client/uploadFF/{sessionId}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/dmlog/disable/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/dmlog/download/{sessionId}` | Excluded read | Reads a streaming troubleshooting session (packet capture, debug log, speed test, DM log) that only a state-changing operation can start |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/dmlog/start/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/dmlog/status/{sessionId}` | Excluded read | Reads a streaming troubleshooting session (packet capture, debug log, speed test, DM log) that only a state-changing operation can start |
| Troubleshooting: Diagnostics | GET | `/dataservice/stream/dmlog/stop/{sessionId}` | State-changing | GET that changes vManage or device state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Network Wide Path Insight | GET | `/dataservice/stream/device/nwpi/exportTrace` | State-changing | GET documented as an action (changes vManage or device state); call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Network Wide Path Insight | POST | `/dataservice/stream/device/nwpi/importTrace` | Unsupported over MCP | File upload (multipart/form-data) is not supported over MCP |
| Troubleshooting: Network Wide Path Insight | POST | `/dataservice/stream/device/nwpi/tasks/create` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Network Wide Path Insight | DELETE | `/dataservice/stream/device/nwpi/tasks/delete/{taskId}` | State-changing | DELETE changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Network Wide Path Insight | POST | `/dataservice/stream/device/nwpi/tasks/stop/{taskId}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Network Wide Path Insight | DELETE | `/dataservice/stream/device/nwpi/trace/delete` | State-changing | DELETE changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Network Wide Path Insight | POST | `/dataservice/stream/device/nwpi/trace/start` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: Network Wide Path Insight | POST | `/dataservice/stream/device/nwpi/trace/stop/{traceId}` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: UMTS | POST | `/dataservice/stream/device/umts` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: UMTS | POST | `/dataservice/stream/device/umts/{deviceUUID}/save` | State-changing | POST changes configuration or state; call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |
| Troubleshooting: UMTS | GET | `/dataservice/stream/device/umts/{operation}/{sessionId}` | State-changing | GET documented as an action (changes vManage or device state); call_api_operation runs it when VMANAGE_ALLOW_WRITE=true and confirm: true |

</details>
<!-- monitoring-inventory:end -->

---

## Installation

Prerequisites: Node.js 20.12+, npm, and HTTPS access to Catalyst SD-WAN Manager.

```bash
git clone https://github.com/waqasdaar/cisco-catalyst-sdwan-mcp.git
cd cisco-catalyst-sdwan-mcp
npm ci
cp .env.example .env        # then edit .env (see Configuration)
npm run build
```

Check that it starts. Press `Ctrl+C` to stop it:

```bash
npm start
# stderr: Cisco Catalyst SD-WAN MCP Server running on stdio
```

The command your MCP client will run is:

```bash
node /absolute/path/to/cisco-catalyst-sdwan-mcp/build/index.js
```

### Recommended: deploy outside cloud-synced folders

If the project is in OneDrive, iCloud Drive, Dropbox or Google Drive, the sync client can move files to the cloud and the server then fails with `ETIMEDOUT` when it starts. Deploy a runtime copy instead:

```bash
npm run deploy
# Deployed to ~/mcp-servers/catalyst-sdwan-mcp
# MCP command: node ~/mcp-servers/catalyst-sdwan-mcp/build/index.js
```

`npm run deploy` builds the server and copies `build/`, `.env` (permissions `600`) and the production dependencies to `~/mcp-servers/catalyst-sdwan-mcp`. Set `CATALYST_SDWAN_MCP_HOME` to use another folder. Run it again after every code or `.env` change, then restart your MCP client.

---

## Configuration

The server reads `.env` from the project (or deployed) root folder. You can also pass the variables through your MCP client's `env` settings. Values the client sets take precedence over `.env`.

| Variable | Required | Default | Description |
|---|---|---|---|
| `VMANAGE_HOST` | Yes | | Manager hostname or IP (no `https://`) |
| `VMANAGE_USERNAME` | Yes | | API user |
| `VMANAGE_PASSWORD` | Yes | | API password |
| `VMANAGE_PORT` | No | `443` | HTTPS port |
| `VMANAGE_USE_JWT` | No | `true` | `false` uses session-cookie auth (Manager releases before 20.18.1) |
| `VMANAGE_ALLOW_WRITE` | No | `false` | `true` allows write operations through `call_api_operation` and the dedicated write tools (each call still needs `confirm: true`). The dedicated write tools (`create_*`, `update_*`, `delete_*`, `associate_*`, `clone_*`, `deploy_*`, and `run_device_diagnostic`) are listed only when this is `true`. |
| `VMANAGE_MIGRATION_AAA_PASSWORD` | No | – | The AAA user password `deploy_template_migration` sets in a configuration group that has an AAA password variable. Never sent to the assistant. |
| `VMANAGE_STATE_DIR` | No | `~/.local/state/cisco-catalyst-sdwan-mcp` | Where `deploy_template_migration` keeps each device's migration state (running config masked, files mode 600) and its per-device lock. Must be writable; mount a volume there to keep it across container restarts. |
| `VMANAGE_TIMEOUT_MS` | No | `120000` | Timeout for real-time device queries (calls with a `deviceId`), which the Manager proxies to the device and can be slow. |
| `VMANAGE_LIST_TIMEOUT_MS` | No | `60000` | Timeout for everything else: inventory, configuration, statistics and login. |
| `VMANAGE_MAX_CONCURRENCY` | No | `8` | Maximum simultaneous requests sent to the Manager |
| `VMANAGE_FABRIC_CONCURRENCY` | No | `VMANAGE_MAX_CONCURRENCY - 2` | Parallel per-edge queries in a fabric-wide sweep (synced data) |
| `VMANAGE_FABRIC_REALTIME_CONCURRENCY` | No | `4` | Parallel per-edge queries in a real-time fabric sweep (`synced: false`) |
| `VMANAGE_FABRIC_DEADLINE_MS` | No | `25000` | Time budget of a fabric-wide sweep; edges not reached are reported under `incomplete` |
| `VMANAGE_FABRIC_MAX_DEVICES` | No | `5000` | Maximum reachable edges per synced sweep (real-time sweeps: 200) |
| `VMANAGE_LOG_TIMING` | No | `false` | `true` logs each vManage call (path, status, duration, retries, cache hits) to stderr. Never logs credentials or response data. |
| `VMANAGE_TLS_FINGERPRINT` | No | | SHA-256 fingerprint of the Manager's certificate (colons optional). Only that certificate is accepted, self-signed or not. Get it with `npm run fingerprint` and compare it with your records before you trust it. |
| `VMANAGE_CA_FILE` | No | | PEM file of an internal CA that signed the Manager's certificate (trusted in addition to Node's CAs) |
| `VMANAGE_TLS_INSECURE` | No | `false` | `true` accepts any certificate, with a warning on stderr. Labs only; prefer `VMANAGE_TLS_FINGERPRINT`. |
| `VMANAGE_TENANT` | No | | Multi-tenant Manager with a provider account: scope every call to this tenant (name, tenant ID, org name or subdomain) |
| `VMANAGE_ALLOW_TENANT_SWITCH` | No | `false` | `true` adds a `tenant` argument to every tool so one server can query several tenants |

### TLS certificate of the Manager

The server verifies the Manager's certificate on every connection (since 1.1.0). It accepts:

1. **A certificate issued by a CA Node trusts**, with a matching host name. This is the default and needs no setting.
2. **A certificate issued by your internal CA**: set `VMANAGE_CA_FILE` to its PEM file.
3. **One specific certificate** (typical for a self-signed lab Manager): pin it with `VMANAGE_TLS_FINGERPRINT`.
   `npm run fingerprint` prints the fingerprint of the certificate the configured Manager presents. Check it
   against the Manager's own records (Administration → Certificates) before you set it. If the certificate changes,
   calls fail with "does not match the pinned fingerprint" until you update it.

`VMANAGE_TLS_INSECURE=true` turns verification off. It exists for throwaway labs only.

Upgrading from 1.0.x, where verification was off: a Manager with a self-signed certificate now needs
`VMANAGE_TLS_FINGERPRINT` (or `VMANAGE_TLS_INSECURE=true`), otherwise calls fail with "The TLS certificate of vManage
… is not trusted".

### Multi-tenant Managers

- **Tenant user:** set `VMANAGE_HOST` to the tenant's Manager URL and use the tenant's credentials. No other setting is needed.
- **Provider user, one tenant:** set `VMANAGE_TENANT`. The server gets a `VSessionId` for that tenant after login (`POST /tenant/{tenantId}/vsessionid`), sends it on every call, and renews it after a re-login or when the Manager rejects it.
- **Provider user, several tenants:** set `VMANAGE_ALLOW_TENANT_SWITCH=true` and pass `tenant` per call, e.g. "List unreachable devices for tenant Org A". Without `tenant`, calls use `VMANAGE_TENANT`, or the provider view if that is unset. Switching is off by default so an assistant cannot reach other tenants unless you allow it.

Cached data (device inventory, fabric results, lists) is kept per tenant, so results never cross tenants, and parallel calls for different tenants are independent. Tenant management calls (`/tenant...`) always run in the provider context.

The OpenAPI spec is cached in `~/.cache/catalyst-sdwan-mcp/` for 24 hours. If the Manager is unreachable, an older cached copy is used. Delete the file to force a refresh after an upgrade.

```dotenv
VMANAGE_HOST=vmanage.example.com
VMANAGE_USERNAME=mcp-readonly
VMANAGE_PASSWORD=change-me
VMANAGE_PORT=443
VMANAGE_USE_JWT=true
VMANAGE_ALLOW_WRITE=false
```

Use a dedicated Manager account. A read-only user group such as `operator` is enough unless you plan to enable writes.

---

## Integrating with MCP clients

In every example below, replace `/absolute/path/to/build/index.js` with your path:
- `~/mcp-servers/catalyst-sdwan-mcp/build/index.js` (expanded) if you used `npm run deploy`
- otherwise `<project>/build/index.js`

On Windows use forward slashes (`C:/mcp/catalyst-sdwan-mcp/build/index.js`) or escaped backslashes in JSON. Clients do not expand `~`, so always give the full path.

### OpenChamber / OpenCode

[OpenChamber](https://github.com/openchamber/openchamber) runs on [OpenCode](https://opencode.ai/), so MCP servers are configured in OpenCode's config. The desktop app bundles OpenCode 2.

1. Add the server to a project config (`opencode.json` in the folder you open in OpenChamber) or to the global config (`~/.config/opencode/opencode.json`).

   **OpenCode 2.x (OpenChamber 2.x)**: servers go under `mcp.servers`:

   ```json
   {
     "$schema": "https://opencode.ai/config.json",
     "mcp": {
       "servers": {
         "catalyst-sdwan": {
           "type": "local",
           "command": ["node", "/absolute/path/to/build/index.js"],
           "timeout": { "startup": 60000 }
         }
       }
     }
   }
   ```

   Or add it from the CLI. Add `--global` to make it available in every project:

   ```bash
   opencode mcp add catalyst-sdwan -- node /absolute/path/to/build/index.js
   ```

   **OpenCode 1.x**: servers go directly under `mcp` and use `enabled`:

   ```json
   {
     "$schema": "https://opencode.ai/config.json",
     "mcp": {
       "catalyst-sdwan": {
         "type": "local",
         "command": ["node", "/absolute/path/to/build/index.js"],
         "enabled": true,
         "timeout": 60000
       }
     }
   }
   ```

2. Restart OpenChamber completely (macOS: `Cmd+Q`, then reopen).
3. Verify with `/mcps` in a session, or from a terminal in the project folder. Use the OpenCode CLI that matches your OpenChamber; the desktop app's copy on macOS is:

   ```bash
   /Applications/OpenChamber.app/Contents/Resources/opencode-cli/opencode mcp list
   # ✓ catalyst-sdwan   connected
   ```

The message *"This file still uses the OpenCode 1 format"* means the config uses the 1.x layout. Move the server under `mcp.servers` as shown above.

### Visual Studio Code (GitHub Copilot)

Requires VS Code with GitHub Copilot Chat in **Agent** mode.

1. Create `.vscode/mcp.json` in your workspace for a single project, or run **MCP: Open User Configuration** from the Command Palette for all workspaces:

   ```json
   {
     "servers": {
       "catalyst-sdwan": {
         "type": "stdio",
         "command": "node",
         "args": ["/absolute/path/to/build/index.js"]
       }
     }
   }
   ```

   To keep the password out of files, let VS Code prompt for it. Values in `env` override `.env`:

   ```json
   {
     "inputs": [
       { "type": "promptString", "id": "vmanage-password", "description": "vManage password", "password": true }
     ],
     "servers": {
       "catalyst-sdwan": {
         "type": "stdio",
         "command": "node",
         "args": ["/absolute/path/to/build/index.js"],
         "env": {
           "VMANAGE_HOST": "vmanage.example.com",
           "VMANAGE_USERNAME": "mcp-readonly",
           "VMANAGE_PASSWORD": "${input:vmanage-password}"
         }
       }
     }
   }
   ```

   If the server lives in the workspace you have open, you can use a relative path. The server then reads `.env` from the project root:

   ```json
   {
     "servers": {
       "catalyst-sdwan": {
         "type": "stdio",
         "command": "node",
         "args": ["${workspaceFolder}/build/index.js"]
       }
     }
   }
   ```

   Alternatively, from a terminal:

   ```bash
   code --add-mcp '{"name":"catalyst-sdwan","command":"node","args":["/absolute/path/to/build/index.js"]}'
   ```

2. Start the server: open `mcp.json` and click **Start** above the server, or run **MCP: List Servers**.
3. In Copilot Chat, switch to **Agent** mode, open the tools picker and make sure the `catalyst-sdwan` tools are enabled.

### Visual Studio 2022

Requires Visual Studio 2022 17.14 or later with GitHub Copilot.

1. Create `.mcp.json` in your solution folder, or `%USERPROFILE%\.mcp.json` for all solutions:

   ```json
   {
     "servers": {
       "catalyst-sdwan": {
         "type": "stdio",
         "command": "node",
         "args": ["C:/mcp/catalyst-sdwan-mcp/build/index.js"]
       }
     }
   }
   ```

2. Open **GitHub Copilot Chat**, select **Agent** mode, click the tools icon and enable the `catalyst-sdwan` tools.

### Cursor

1. Edit `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project), or use **Settings → MCP → Add new MCP server**:

   ```json
   {
     "mcpServers": {
       "catalyst-sdwan": {
         "command": "node",
         "args": ["/absolute/path/to/build/index.js"]
       }
     }
   }
   ```

   Optionally add `"env": { "VMANAGE_HOST": "...", ... }` instead of using `.env`.

2. Open **Settings → MCP** and check that `catalyst-sdwan` shows a green status and lists its tools.
3. Use the tools from the Agent chat.

### Claude Desktop

1. Open **Settings → Developer → Edit Config**, or edit the file directly:
   - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - Windows: `%APPDATA%\Claude\claude_desktop_config.json`

   ```json
   {
     "mcpServers": {
       "catalyst-sdwan": {
         "command": "node",
         "args": ["/absolute/path/to/build/index.js"]
       }
     }
   }
   ```

2. Restart Claude Desktop. The tools appear under the tools (hammer) icon in the chat box.

### Claude Code

```bash
claude mcp add catalyst-sdwan --scope user -- node /absolute/path/to/build/index.js
claude mcp list
```

### Windsurf

Edit `~/.codeium/windsurf/mcp_config.json`, then refresh the MCP servers in Cascade:

```json
{
  "mcpServers": {
    "catalyst-sdwan": {
      "command": "node",
      "args": ["/absolute/path/to/build/index.js"]
    }
  }
}
```

### Docker

Build the image:

```bash
docker build -t catalyst-sdwan-mcp:latest .
```

MCP clients start the container per session over stdio. Pass the settings with `--env-file`; the image never contains `.env`. Example for Cursor or Claude Desktop:

```json
{
  "mcpServers": {
    "catalyst-sdwan": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "--env-file", "/absolute/path/to/.env", "catalyst-sdwan-mcp:latest"]
    }
  }
}
```

Example for VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "catalyst-sdwan": {
      "type": "stdio",
      "command": "docker",
      "args": ["run", "-i", "--rm", "--env-file", "/absolute/path/to/.env", "catalyst-sdwan-mcp:latest"]
    }
  }
}
```

Example for OpenCode 2.x / OpenChamber (`opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "catalyst-sdwan": {
        "type": "local",
        "command": ["docker", "run", "-i", "--rm", "--env-file", "/absolute/path/to/.env", "catalyst-sdwan-mcp:latest"]
      }
    }
  }
}
```

---

## Examples

### Sample session

Representative answers from a lab fabric (Manager 26.2.1, Catalyst 8000V edges). Names and addresses are anonymized.

**"How many devices are in the SD-WAN fabric?"** → `list_devices`

| Type | Count | Reachable |
|---|---|---|
| vManage | 1 | 1 |
| vSmart | 2 | 2 |
| vBond | 1 | 1 |
| WAN edge | 13 | 13 |

Total: 17 devices, all reachable.

**"List the total number of TLOCs on Branch-1."** → `get_control_wan_interfaces`, `get_omp_tlocs`

| Color | Interface | Encap | State |
|---|---|---|---|
| `private1` | GigabitEthernet1 | IPsec | up |
| `mpls` | GigabitEthernet2 | IPsec | up |

Total: 2 TLOCs, each advertised over OMP to both Controllers.

**"How many configuration groups are on vManage, and which one configures the branch sites?"** → `list_config_groups`, `get_config_group`

6 configuration groups. Example mapping:

| Sites | Configuration group |
|---|---|
| Hub-1, Hub-2 | Hub-CG |
| Branch-1, Branch-2 | Branch-CG (added by tag rule) |

**"Is OSPF running on Branch-1?"** → `get_ospf_interfaces` (`version: "ospfv2"` and `"ospfv3"`), `get_ospf_neighbors`

| Version | Interface | VPN | Area | Network type | State |
|---|---|---|---|---|---|
| OSPFv2 | GigabitEthernet3 | 10 | 0 | broadcast | DR |
| OSPFv3 (IPv6) | GigabitEthernet3 | 10 | 0 | point-to-point | point-to-point |

OSPF runs in service VPN 10 with one OSPFv2 neighbor on GigabitEthernet3. `get_ospf_process` returns no rows on this device, so the answer is based on interfaces and neighbors.

**"Show the BGP neighbors and routes of Branch-1, and the BGP features in its service profile."** → `get_bgp_neighbors`, `get_bgp_routes`, `get_bgp_config`

2 BGP neighbors, 16 BGP routes; the service profile contains 2 BGP features.

### Natural-language prompts

| Ask your assistant | Tools it uses |
|---|---|
| "List all SD-WAN devices with hostname, type, model, system IP, site ID, reachability and version." | `list_devices` |
| "Give me an overview of the UX 2.0 configuration: which configuration groups are out of sync or failed?" | `get_ux2_overview` |
| "Which devices are in configuration group *Branch-CG*, and what are their variable values?" | `get_config_group`, `get_config_group_device_variables` |
| "What would configuration group *Branch-CG* change on *Branch-1* if I deployed it now?" | `preview_config_group_device_config` |
| "What would policy group *EMEA-Policy-Group* change on *EMEA-Paris*?" | `preview_group_device_config` |
| "Which settings would deploying *Branch-CG* drop or change on *Branch-1*?" | `preview_config_group_device_config` (`view: "review"`) |
| "Add *Branch-3* to *Branch-CG*, set its variables, show me the diff, then deploy." *(writes enabled)* | `associate_group_devices`, `update_group_variables`, `preview_config_group_device_config`, `deploy_group` |
| "Show the features in the *Branch-Transport* transport profile." | `get_feature_profile` |
| "Does the Controller's OMP table hold every route? Compare it with its OMP summary." | `get_omp_routes` (per `vpn_id` if `manager_row_limit` is set), `get_omp_summary` |
| "Which sites are in the network hierarchy, and what is under the *EMEA* region?" | `get_network_hierarchy` (`label: "site"`, then `node: "EMEA"`) |
| "Which Cyber Vision centers are configured, and add *CV-1* at 10.10.10.10." *(writes enabled for the add)* | `get_hierarchy_cybervision`, `create_hierarchy_cybervision` |
| "Which devices are unreachable, and what do their control connection histories show?" | `list_devices`, `get_control_connections_history` |
| "Show the OMP routes that Branch-1 receives in VPN 10." | `get_omp_routes` (`vpn_id: "10"`) |
| "Which TLOCs does Branch-1 advertise, and are its BFD sessions up?" | `get_omp_tlocs`, `get_bfd_sessions` |
| "Give me a fabric-wide control-plane summary: control connections and OMP peers per device." | `get_control_network_summary` |
| "How many WAN edges are authorized on the validator?" | `get_validator_valid_devices` |
| "Show OSPF neighbors on Branch-1." | `get_ospf_neighbors` |
| "Which interfaces run OSPFv3 on Branch-1, and in which area?" | `get_ospf_interfaces` (`version: "ospfv3"`) |
| "Show the external LSAs in the OSPF database of Hub-1." | `get_ospf_database` (`view: "external"`) |
| "Which BGP neighbors does Hub-1 have in VPN 10, and which routes does it learn from 198.51.100.9?" | `get_bgp_neighbors` (`vpn_id`), `get_bgp_routes` (`nexthop`) |
| "Which BGP and OSPF features does the *Branch-Service* profile contain, and which VPNs use them?" | `get_bgp_config`, `get_ospf_config` (with `vpn_feature_id`) |
| "What fields do I need to create a BGP feature in a transport profile?" | `get_bgp_feature_schema` |
| "Create a BGP feature for AS 65001 in *Branch-Service* and attach it to the VPN 10 feature." *(writes enabled)* | `create_bgp_feature`, `associate_bgp_feature` |
| "Detach the OSPFv3 IPv6 feature from VPN 10 and delete it." *(writes enabled)* | `delete_ospf_feature` (with, then without `vpn_feature_id`) |
| "Which BGP, OSPF and OSPFv3 feature templates exist, and which device templates use them?" | `list_routing_templates`, `get_routing_template` |
| "Copy the *BGP-Hub* template as *BGP-Hub-Lab*." *(writes enabled)* | `clone_routing_template` |
| "Is EIGRP running on Branch-3, and does it have feasible successors?" | `get_eigrp_interfaces`, `get_eigrp_topology` |
| "Which EIGRP features does *Branch-Service* contain, and which LAN VPNs use them?" | `get_eigrp_config` (with `vpn_feature_id`) |
| "Create an EIGRP AS 100 feature in *Branch-Service* and attach it to the VPN 20 feature." *(writes enabled)* | `create_eigrp_feature`, `associate_eigrp_feature` |
| "Which EIGRP feature templates exist, and what fields does one have?" | `list_routing_templates` (`protocol: "eigrp"`), `get_routing_template_schema` (`template_type: "eigrp"`) |
| "Which IGMP groups has Branch-1 joined, and which PIM RP does it use?" | `get_igmp_status`, `get_pim_status` (`view: "rp-mapping"`) |
| "Is multicast traffic forwarded on Hub-1, and through which replicator?" | `get_mfib` (`view: "oil"`), `get_multicast_status` (`view: "replicator"`) |
| "Create a multicast feature in *Branch-Service* and attach it to VPN 10." *(writes enabled)* | `get_multicast_feature_schema`, `create_multicast_feature`, `associate_multicast_feature` |
| "Which IPv6 routes does Branch-1 learn over OMP in VPN 10?" | `get_ipv6_status` (`view: "routes"`, `vpn_id: "10"`, `protocol: "omp"`) |
| "Show the IPv6 neighbor cache and IPv6 interface statistics of Hub-1." | `get_ipv6_status` (`view: "nd"`, then `"interface-stats"`) |
| "Which IPv6 prefix lists and IPv6 ACLs exist, and what CLI does the ACL render to?" | `get_ipv6_policy_object` (`kind`, `preview: true`) |
| "Create an IPv6 tracker and attach it to the WAN interface of the Transport profile." *(writes enabled)* | `get_ipv6_tracker` (`schema_type`), `create_ipv6_tracker`, `associate_ipv6_tracker` |
| "Is RIP or RIPng configured anywhere?" | `list_cli_addons` and `list_cli_templates` (`contains: "router rip"`) |
| "Add RIPng to the *Branch-CLI* profile, redistributing connected routes." *(writes enabled)* | `create_cli_addon` |
| "Which certificates expire soon, and are there active critical alarms?" | `get_certificate_summary`, `list_alarms` |
| "List the centralized policies and the device templates in use." | `list_policies`, `list_device_templates` |

### Tool calls (JSON arguments)

Received OMP routes in one VPN:

```json
{ "name": "get_omp_routes", "arguments": { "device_id": "Branch-1", "direction": "received", "vpn_id": "10" } }
```

One prefix, IPv4 or IPv6 (the Manager looks it up in the whole table, beyond its 4,000-row limit):

```json
{ "name": "get_omp_routes", "arguments": { "device_id": "vSmart-1", "prefix": "10.17.247.0/24" } }
```

```json
{ "name": "get_omp_routes", "arguments": { "device_id": "vSmart-1", "family": "ipv6", "prefix": "2001:db8:10::/48" } }
```

Network hierarchy: all sites, one node by name, path or site ID, and Cyber Vision centers (Global node by default):

```json
{ "name": "get_network_hierarchy", "arguments": { "label": "site", "fields": ["name", "hierarchyPath", "siteId"] } }
```

```json
{ "name": "get_network_hierarchy", "arguments": { "node": "Global/EMEA/France" } }
```

```json
{
  "name": "create_hierarchy_cybervision",
  "arguments": {
    "body": { "data": { "cvCenterInstances": [{ "cvName": { "value": "CV-1" }, "cvAddress": { "value": "10.10.10.10" }, "cvKey": { "value": "<cyber-vision-token>" }, "cvVPNInterface": { "value": 1 } }] } },
    "confirm": true
  }
}
```

```json
{ "name": "delete_hierarchy_cybervision", "arguments": { "center_name": "CV-1", "confirm": true } }
```

Routing protocol monitoring (BGP with filters, OSPFv3, OSPF database):

```json
{ "name": "get_bgp_neighbors", "arguments": { "device_id": "Hub-1", "vpn_id": "10", "as": "65010" } }
```

```json
{ "name": "get_bgp_routes", "arguments": { "device_id": "Hub-1", "prefix": "10.1.0.0/16" } }
```

```json
{ "name": "get_ospf_neighbors", "arguments": { "device_id": "Branch-1", "version": "ospfv3" } }
```

```json
{ "name": "get_ospf_database", "arguments": { "device_id": "Hub-1", "view": "external" } }
```

```json
{ "name": "get_eigrp_topology", "arguments": { "device_id": "Branch-3" } }
```

EIGRP features exist only in service profiles; create one, then attach it to a LAN VPN feature:

```json
{
  "name": "create_eigrp_feature",
  "arguments": {
    "profile_type": "service",
    "profile": "Branch-Service",
    "body": { "name": "EIGRP-100", "description": "Branch EIGRP", "data": { "asNum": { "optionType": "global", "value": 100 } } },
    "confirm": true
  }
}
```

```json
{
  "name": "associate_eigrp_feature",
  "arguments": { "profile_type": "service", "profile": "Branch-Service", "vpn_feature_id": "<lan-vpn-feature-id>", "feature_id": "<eigrp-feature-id>", "confirm": true }
}
```

UX 2.0 routing features (read):

```json
{ "name": "get_ospf_config", "arguments": { "profile_type": "service", "profile": "Branch-Service", "version": "ospfv3-ipv6" } }
```

```json
{ "name": "get_bgp_config", "arguments": { "solution": "sd-routing", "profile_type": "transport", "profile": "WAN-Transport", "global_vrf": true } }
```

```json
{ "name": "get_bgp_feature_schema", "arguments": { "profile_type": "service", "schema_type": "post" } }
```

UX 2.0 routing features (write; `VMANAGE_ALLOW_WRITE=true` and user approval). Create the feature, then attach it to a VPN feature with the returned ID. Take the `data` fields from `get_bgp_feature_schema` or from an existing feature in `get_bgp_config`:

```json
{
  "name": "create_bgp_feature",
  "arguments": {
    "profile_type": "service",
    "profile": "Branch-Service",
    "body": { "name": "BGP-65001", "description": "Branch BGP", "data": { "asNum": { "optionType": "global", "value": 65001 } } },
    "confirm": true
  }
}
```

```json
{
  "name": "associate_bgp_feature",
  "arguments": { "profile_type": "service", "profile": "Branch-Service", "vpn_feature_id": "<lan-vpn-feature-id>", "feature_id": "<bgp-feature-id>", "confirm": true }
}
```

```json
{
  "name": "delete_ospf_feature",
  "arguments": { "profile_type": "service", "profile": "Branch-Service", "version": "ospfv3-ipv6", "vpn_feature_id": "<lan-vpn-feature-id>", "feature_id": "<ospfv3-feature-id>", "confirm": true }
}
```

IPv6 monitoring, policy objects and trackers:

```json
{ "name": "get_ipv6_status", "arguments": { "device_id": "Branch-1", "view": "routes", "vpn_id": "10", "protocol": "omp" } }
```

```json
{ "name": "get_ipv6_status", "arguments": { "device_id": "Branch-1", "view": "omp-received", "count_by": "vpn-id" } }
```

```json
{ "name": "get_ipv6_policy_object", "arguments": { "kind": "acl", "object_id": "<aclv6-definition-id>", "preview": true } }
```

```json
{
  "name": "create_ipv6_policy_object",
  "arguments": {
    "kind": "prefix-list",
    "body": { "name": "Branch-v6", "description": "Branch LAN prefixes", "entries": [{ "ipv6Prefix": "2001:db8:10::/48" }] },
    "confirm": true
  }
}
```

```json
{
  "name": "associate_ipv6_tracker",
  "arguments": {
    "profile": "Transport",
    "vpn_feature_id": "<wan-vpn-feature-id>",
    "interface_type": "ethernet",
    "interface_feature_id": "<wan-interface-feature-id>",
    "tracker_id": "<ipv6-tracker-id>",
    "confirm": true
  }
}
```

Multicast monitoring and configuration:

```json
{ "name": "get_pim_status", "arguments": { "device_id": "Branch-1", "view": "rp-mapping" } }
```

```json
{ "name": "get_mfib", "arguments": { "device_id": "Hub-1", "view": "oil" } }
```

```json
{ "name": "get_multicast_config", "arguments": { "profile_type": "service", "profile": "Branch-Service", "vpn_feature_id": "<lan-vpn-feature-id>" } }
```

CLI add-ons (RIP and RIPng have no dedicated API, so they are configured as CLI). Find where RIP is configured, then add a RIPng block to a UX 2.0 CLI profile:

```json
{ "name": "list_cli_addons", "arguments": { "contains": "router rip" } }
```

```json
{
  "name": "create_cli_addon",
  "arguments": {
    "profile": "Branch-CLI",
    "name": "RIPng-LAN",
    "description": "RIPng on LAN VPN 10",
    "config": "ipv6 router rip RIPNG\n redistribute connected\n!\ninterface GigabitEthernet3\n ipv6 rip RIPNG enable",
    "confirm": true
  }
}
```

The UX 1.0 equivalent:

```json
{
  "name": "create_cli_template",
  "arguments": { "name": "RIP-v2", "config": "router rip\n version 2\n network 10.0.0.0\n no auto-summary", "device_types": ["vedge-C8000V"], "confirm": true }
}
```

UX 1.0 routing feature templates:

```json
{ "name": "list_routing_templates", "arguments": { "protocol": "ospfv3" } }
```

```json
{ "name": "get_routing_template_schema", "arguments": { "template_type": "cisco_ospf" } }
```

```json
{ "name": "clone_routing_template", "arguments": { "template_id": "<template-id>", "name": "BGP-Hub-Lab", "description": "Lab copy", "confirm": true } }
```

```json
{
  "name": "create_routing_template",
  "arguments": {
    "body": {
      "templateName": "BGP-65001",
      "templateDescription": "Branch BGP",
      "templateType": "cisco_bgp",
      "deviceType": ["vedge-C8000V"],
      "templateMinVersion": "15.0.0",
      "templateDefinition": { },
      "factoryDefault": false
    },
    "confirm": true
  }
}
```

Fill `templateDefinition` from `get_routing_template_schema`, or start from an existing template with `clone_routing_template` and change it with `update_routing_template`.

Find an API operation, check its parameters, then call it (works for any operation, including those that also have a dedicated tool):

```json
{ "name": "search_api_operations", "arguments": { "query": "ospf neighbor" } }
```

```json
{ "name": "describe_api_operation", "arguments": { "operation_id": "createOSPFNeighbors" } }
```

```json
{ "name": "call_api_operation", "arguments": { "operation_id": "createOSPFNeighbors", "query": { "deviceId": "<system-ip>" }, "max_items": 50 } }
```

Path parameters and statistics queries:

```json
{
  "name": "call_api_operation",
  "arguments": {
    "operation_id": "getMasterTemplateDefinition",
    "path_params": { "templateId": "<template-id>" }
  }
}
```

```json
{
  "name": "call_api_operation",
  "arguments": {
    "operation_id": "postDocCount_MonitoringAlarmsDetails_1604",
    "body": { "query": { "condition": "AND", "rules": [{ "field": "entry_time", "type": "date", "operator": "last_n_hours", "value": ["24"] }] } }
  }
}
```

Operation IDs can differ between Manager releases. Use `search_api_operations` to find the ID on your release.

Statistics `.../page` operations return results in pages with a `scrollId`. `all_pages: true` keeps fetching pages until `max_items` rows are collected (up to 50 pages):

```json
{
  "name": "call_api_operation",
  "arguments": {
    "operation_id": "getPostStatBulkRawData_MonitoringApplicationAwareRouting_2504",
    "query": { "count": 100 },
    "body": { "query": { "condition": "AND", "rules": [{ "field": "entry_time", "type": "date", "operator": "last_n_hours", "value": ["1"] }] } },
    "all_pages": true,
    "max_items": 500
  }
}
```

A write operation, when `VMANAGE_ALLOW_WRITE=true`, after the user has approved it:

```json
{ "name": "call_api_operation", "arguments": { "operation_id": "<write-operation-id>", "body": { }, "confirm": true } }
```

Without `confirm: true`, or with writes disabled, the server refuses the call and explains why.

---

## Security

- **Read-only by default.** POST, PUT and DELETE operations, and GETs documented as actions, are refused unless `VMANAGE_ALLOW_WRITE=true`. Each write call then also needs `confirm: true`, which assistants should set only after the user approves. The dedicated write tools are not even listed until writes are enabled.
- **Scoped write tools.** The BGP, OSPF and routing template write tools run through the same gate as `call_api_operation`: the request is resolved to an operation in the Manager's spec and validated before it is sent. They only reach their own protocol's features or templates; IDs must be UUIDs, and a template of another type (for example `cisco_vpn`) is refused. A template's type cannot be changed by an update. Profile and template changes are never deployed to devices by these tools.
- **Monitoring tools cannot change anything.** Each monitoring view is checked against the connected Manager's spec before it runs: a read tool refuses any operation classified as state-changing, and deprecated operations are refused. `run_device_diagnostic` makes the device send traffic (ping, traceroute), so it is treated as a write: listed only with `VMANAGE_ALLOW_WRITE=true`, and every call needs `confirm: true`. Device running configurations are not offered by the monitoring tools, because they can contain secrets.
- **Blocked endpoints.** Operations that issue or expose tokens, passwords, OTPs, credentials or bootstrap configurations are never callable. Neither are file uploads or server-sent event streams.
- **Validation.** Path and query parameters must exist in the spec, required ones must be present, and types and enums are checked. Path values are URL-encoded and `.`/`..` are rejected.
- **Redaction and limits.** Values of keys such as `password`, `token`, `csrf` and `sessionId` are replaced with `***redacted***`. List responses are capped (default 200 rows, `max_items` to change) and output stays under 200,000 characters.
- **Masked device configurations.** The group previews (`preview_config_group_device_config`, `preview_group_device_config`) replace secret values in the running and rendered configurations with `****`, in every view: passwords and secrets (including type 5/8/9 hashes, which can be cracked offline), enable and shared secrets, OSPF authentication and MD5 keys, key-chain key strings, IKE pre-shared keys and PSKs, SIG partner and API keys, SNMP communities and SNMPv3 auth/priv passwords. The encryption type is kept (`secret 9 ****`). The `diff` and `review` views compare the unmasked configurations and mask only the lines they return, so a changed secret is still reported as a change. Route-map communities, `crypto key generate` and key-chain IDs are not secrets and stay readable. Masking is pattern-based; review a preview before sharing it.
- **TLS.** The Manager's certificate is verified on every connection: a trusted CA, your internal CA (`VMANAGE_CA_FILE`), or exactly one pinned certificate (`VMANAGE_TLS_FINGERPRINT`). Turning verification off needs `VMANAGE_TLS_INSECURE=true` and logs a warning. With a pinned certificate, TLS sessions are not resumed, so every new connection presents the certificate and is checked.
- **Credentials.** Keep `.env` out of version control (it is in `.gitignore`), restrict its permissions (`chmod 600 .env`), and use a dedicated least-privilege Manager account.
- **Access-level detection is a heuristic.** It uses the operationId and spec description. Test against a lab Manager before you enable writes on a production fabric.

---

## Testing and verification

Five test suites check the server. `npm test` and `npm run verify:monitoring` run without a Manager; the others call a real Manager and send **read operations only**.

| Command | Needs a Manager | What it checks | Runs in CI |
|---|---|---|---|
| `npm test` | No (simulated vManage) | 395 checks: every tool family, spec coverage of all routing/multicast/IPv6/CLI, configuration/policy/topology group, network-hierarchy and monitoring/troubleshooting operations, write protection, input validation, resilience, concurrency, large answers, multi-tenancy, tool-list size | Yes: Node.js 20, 22 and 24 |
| `npm run verify:monitoring` | No (bundled 26.2.1 spec) | Every Monitoring, Real-Time Monitoring and Troubleshooting operation is implemented by a tool or excluded with a reason; every monitoring view is a supported, non-deprecated operation of the right access level. `-- --write` regenerates the [inventory](#monitoring-and-troubleshooting-inventory) | No (run it after `npm run build`) |
| `npm run test:monitoring -- <edge> [<controller>]` | Yes (≈15 min) | Every view of the read monitoring tools and every `query_statistics` operation, with safe inputs (last hour, VPN 0, the given devices); writes `monitoring_live.json`. `MONITORING_LIVE_RETRY=<report>` reruns only the calls that were not ok. Never calls `run_device_diagnostic` | No |
| `npm run test:control-plane -- <edge> <controller> <validator>` | Yes | 39 control-plane, OMP and Validator calls plus 3 input-validation checks | No |
| `npm run test:ux2 -- <edge-hostname>` | Yes | UX 2.0, fabric-wide, paging and response-shaping tools; hostname resolution, parallel calls, error handling, with timings | No |
| `npm run verify:api -- <edge> <controller> <validator>` | Yes (≈25 min) | Every read operation that needs no IDs (≈1,260 on 26.2) plus every dedicated read tool; writes [API_COVERAGE.md](API_COVERAGE.md) and [api_coverage.csv](api_coverage.csv) | No |

```bash
npm run build                 # compile TypeScript
npm test                      # offline tests against a simulated vManage (no lab needed; runs in CI)
npm run verify:monitoring     # monitoring/troubleshooting coverage against the bundled 26.2.1 spec (no lab needed)
npm run test:monitoring -- <edge> <controller>
# <edge>, <controller>, <validator>: hostname or system IP of a WAN edge, Controller and Validator in your fabric
npm run test:control-plane -- <edge> <controller> <validator>
npm run test:ux2 -- <edge-hostname>
npm run verify:api -- <edge> <controller> <validator>
```

### Offline tests (`npm test`)

`npm test` starts a simulated Manager on localhost (HTTPS with a throwaway certificate created by `openssl`) that serves the real 26.2.1 OpenAPI spec, and drives the real MCP server against it over stdio. GitHub Actions runs it on every push and pull request ([.github/workflows/ci.yml](.github/workflows/ci.yml)).

| Area | What is checked |
|---|---|
| Tool list | 128 tools on a read-only server with no write tool listed, 171 with `VMANAGE_ALLOW_WRITE=true`; the read-only tool list stays under 130 KB |
| Service insertion | Chain mapping; attachments found in nested parcels and other parcels left out; attachment schema with `schemaType`; only the UX 2.0 traffic-policy and UX 1.0 data-policy sequences with a service action kept; unknown view, profile and schema type rejected |
| Monitoring and troubleshooting | All 514 tool views (505 views plus 9 synced copies) and 187 `query_statistics` dataset operations call exactly their spec operation with the device resolved; view listing; the default views of `get_bfd_summary` and `get_control_summary` unchanged; 13 input errors refused before any request (unknown view or device, `device_id` on a fabric-wide view, unknown or missing parameters, path traversal, deprecated dataset, diagnostics on a read-only server); HTTP 500 reported, 503 retried, malformed JSON and timeouts handled; a 50,000-row answer paged, filtered and counted; identical concurrent calls combined; 40 parallel calls held to 8 in flight; server memory bounded; `run_device_diagnostic` write gate and body |
| Client and resilience | Hostname resolution, `Retry-After` retries on 503, re-login after an expired token, session-cookie login and logout, fail-fast when the Manager is unreachable, real-time vs. list timeouts named in the error |
| Response shaping | `fields`, `filter`, `count_by`, `offset`/`limit` paging, truncation with a `nextOffset` cursor on a 3,000-device inventory |
| OMP routes | A 4,600-path Controller table cut at 4,000 rows by the simulated Manager: `manager_row_limit`, `vpn_id` and `prefix` sent to the Manager, a VPN and a prefix beyond the cut read whole, `family: ipv6` and `all`, the IPv4 default unchanged, an unknown `family` refused, a Manager that ignores the filters (`manager_filter: ignored`) |
| Fabric-wide tools | Health table and Manager deployment detection, BFD and TLOC sweeps: concurrency cap, time budget with resume, overload breaker, synced data re-checked live |
| Multi-tenancy | Fixed tenant, per-call tenant switching, `VSessionId` reuse and renewal, cache isolation between tenants |
| API catalog | Statistics paging with `all_pages`, refusal of paging on non-paged operations, write gate on `call_api_operation` |
| Routing, multicast, IPv6 and CLI | Spec coverage (below), method/path/query/body of every request, per-view filters, read-only previews |
| Write protection | Every write tool is refused while `VMANAGE_ALLOW_WRITE=false`, and refused without `confirm: true` when writes are enabled; nothing reaches the Manager in either case |
| Input validation | Non-UUID IDs, unknown views/versions/scopes, wrong profile types and solutions, wrong template types, oversized CLI text and empty updates are rejected before any request |
| Secret masking | No password, hash, SIG key or SNMP community reaches the assistant in the `diff`, `review` or `both` view of either group preview; a changed secret still shows in the diff and in `secretsChanged`; masking of IOS XE secret forms (OSPF, SNMPv3, PSK, key chains) and non-secrets left readable |
| Review view | Dropped, changed, added and default settings sorted with their section; SIG settings apart when a policy group has the configuration group's name; repeated settings (name servers) paired one to one |

#### Coverage by area

Every one of the 171 tools belongs to one area below. **Offline** is what `npm test` checks against the simulated Manager. **Live** is the suite that runs the tools against a real 26.2.1 Manager. Read tools are verified live; write tools only up to the write gate, because writes are disabled on the lab.

| Area | UX | Tools | vManage APIs the tools call | Offline (`npm test`) | Live |
|---|---|---:|---|---|---|
| API catalog | – | 4 | Any of the 4,128 spec operations, validated against the spec | Statistics paging (`all_pages`), write gate, refusal of paging on non-paged operations | `test:ux2`, `verify:api` |
| Fabric-wide health, BFD and TLOCs | – | 3 | `/health/devices`, `/device`, `/device/bfd/sessions`, `/device/control/waninterface`, `/clusterManagement/*`, `/alarms`, `/certificate/stats/summary` | Health table, Manager deployment, sweeps: concurrency cap, time budget with resume, overload breaker, synced data re-checked live | `test:ux2` (cross-checked with per-device tools) |
| Devices and inventory | – | 5 | `/device`, `/device/reachable`, `/device/vedgeinventory/detail` | Hostname resolution, `fields`/`filter`/`count_by`/paging and truncation on a 3,000-device inventory | `test:ux2`, `verify:api` |
| Control plane, OMP, Validator | – | 28 | `/device/control/*`, `/device/omp/*` (OMP routes also `/ompIpv6`), `/device/orchestrator/*` | `Retry-After` retry, re-login after an expired token; OMP routes above the Manager's 4,000-row limit (filters sent to the Manager, limit reported, IPv6) | `test:control-plane` (42/42) |
| Data plane, interfaces, system | – | 9 | `/device/bfd/*`, `/device/interface`, `/device/system/status`, `/device/arp`, `/device/vpn`, `/device/tloc`, `/device/bridge/table` | Real-time timeout, unknown-device rejection | `test:ux2`, `verify:api` |
| App-aware routing, flows, statistics | – | 7 | `/device/app-route/*`, `/device/cflowd/*`, `/device/app/log/*`, `/device/sdwan-stats` | – | `verify:api` |
| BGP | 2.0 | 9 | `/device/bgp/*`, `/v1/feature-profile/{sdwan,sd-routing}/{service,transport}/.../routing/bgp` | Full spec sweep (see next table) | `verify:api` (read tools) |
| OSPF and OSPFv3 | 2.0 | 10 | `/device/ospf/*`, `/v1/feature-profile/.../routing/{ospf,ospfv3/ipv4,ospfv3/ipv6}` | Full spec sweep | `verify:api` (read tools) |
| EIGRP | 2.0 | 8 | `/device/eigrp/*`, `/v1/feature-profile/.../service/.../routing/eigrp` | Full spec sweep | `verify:api` (read tools) |
| Multicast: IGMP, PIM, MFIB | 2.0 | 10 | `/device/{igmp,pim,multicast}/*`, `/device/ip/mfib*`, `/v1/feature-profile/sdwan/service/.../routing/multicast` | Full spec sweep | `verify:api` (read tools) |
| IPv6 | 1.0 and 2.0 | 11 | `/device/ipv6/*`, `/device/ip/ipRoutes`, `/template/policy/{list,definition}/*v6*`, `/v1/feature-profile/sdwan/transport/.../ipv6-tracker*` | Full spec sweep | `verify:api` (read tools) |
| **Configuration groups, policy groups, topology groups** | 2.0 | 21 | `/v1/config-group`, `/v1/policy-group`, `/v1/topology-group`, with `/{id}`, `/device/associate`, `/device/variables[/schema]`, `/device/deploy`, `/rules[/preview]` and `/device/{id}/preview` (read-only render) | Full spec sweep (40 operations), device-name to UUID resolution, write protection, cache invalidation after a write | `test:ux2`, `verify:api`; the 3 tools that need a group were run by hand |
| **Feature profiles and network hierarchy** | 2.0 | 6 | `/v1/feature-profile/{solution}/{type}[/{id}]`, `/v1/network-hierarchy[/{id}]`, `/v1/network-hierarchy/{id}/network-settings/cybervisioncenters[/id, /{cvId}]` | Full spec sweep of the network hierarchy (4 operations), node lookup by ID, path, site ID and name (ambiguous names refused), `label` filter, Global default, profile-name lookup | `test:ux2`, `verify:api` |
| UX 2.0 CLI add-ons | 2.0 | 5 | `/v1/feature-profile/{sdwan,sd-routing}/cli/{id}/config` | Full spec sweep | `verify:api`; `get_cli_addon` run by hand |
| **Device and feature templates** | 1.0 | 4 | `/template/device`, `/template/feature`, `/template/device/config/attached/{id}`, `/template/{device,feature}/object/{id}` | List timeout | `verify:api` |
| **Policies, policy lists, policy definitions** | 1.0 | 3 | `/template/policy/{vsmart,vedge,security}`, `/template/policy/list/{type}`, `/template/policy/definition/{type}` | – | `verify:api` |
| Routing and multicast feature templates | 1.0 | 7 | `/template/feature` (list, object, device templates, type definition, create, update, delete, clone) | Requests, template-type guard | `verify:api` (list and schema; the lab has no routing templates to read) |
| CLI add-on templates | 1.0 | 5 | `/template/feature` (list, object, device templates, create, update, delete) | Requests, template-type guard, `contains` search | `verify:api` (list; the lab has no CLI templates to read) |
| Cloud OnRamp and administration | – | 8 | `/template/cloudx/*`, `/alarms`, `/certificate/stats/summary`, `/clusterManagement/health/status`, `/template/policy/customapp` | – | `verify:api` |
| **Monitoring and troubleshooting (1.3.0)** | – | 7 | 821 operations of the Monitoring, Real-Time Monitoring and Troubleshooting categories (see the [inventory](#monitoring-and-troubleshooting-inventory)) | Full spec sweep of every view and statistics operation, errors, retries, timeouts, large answers, concurrency, diagnostics write gate | `test:monitoring` (no server-side failure in 701 calls) |
| **Service chaining and service insertion (1.4.0)** | 2.0 and 1.0 | 1 | `/v1/service-insertion/service-chain-mapping`, `/v1/feature-profile/sdwan/{service,application-priority}[/{id}]?details=true`, `/v1/feature-profile/sdwan/service/service-insertion-attachment/schema`, `/template/policy/definition/data[/{id}]` | Every view, filtering of attachments and policy sequences, input errors | All 4 views on 26.2.1 (the lab has no service chains, so the lists are empty) |
| **Total** | | **171** | | | |

Every write tool (42) is additionally checked offline for refusal while `VMANAGE_ALLOW_WRITE=false` and without `confirm: true`, and for the exact method, path and body when allowed. Live, write tools were checked only up to the write gate (writes disabled on the lab).

#### Spec sweeps

For the areas marked "Full spec sweep", the tests read every operation of the area from the published 26.2.1 spec, call every tool with every scope (solution, profile type, VPN/VRF, interface, version), and fail if an operation is never reached or a tool calls a path that is not in the spec.

OSPF and OSPFv3 share the same 10 tools; the `version` argument selects the protocol (`ospfv2`/`ospfv3` for monitoring, `ospf`/`ospfv3-ipv4`/`ospfv3-ipv6` for features). Their 144 spec operations are split into two rows so each protocol's share is visible; the two rows add up to the OSPF total.

| Area | Monitoring reads | Configuration reads | Read-only previews | Writes (POST/PUT/DELETE) | Total operations | Tools |
|---|---:|---:|---:|---:|---:|---:|
| BGP | 3 | 22 | – | 30 | 55 | 9 |
| OSPFv2 | 7 | 18 | – | 27 | 52 | 10 (shared with OSPFv3) |
| OSPFv3 (IPv4 and IPv6 address families) | 2 | 36 | – | 54 | 92 | Same 10 tools |
| EIGRP | 3 | 8 | – | 12 | 23 | 8 |
| Multicast | 15 | 5 | – | 6 | 26 | 10 |
| IPv6 (without OSPFv3) | 15 | 28 | 4 | 36 | 83 | 11 |
| UX 2.0 CLI add-ons | – | 4 | – | 6 | 10 | 5 |
| UX 2.0 configuration, policy and topology groups | – | 15 | 5 | 20 | 40 | 21 |
| UX 2.0 network hierarchy (Cyber Vision network settings) | – | 2 | – | 2 | 4 | 3 |
| **Total** | **45** | **138** | **9** | **193** | **385** | **74** |

- **Monitoring reads** are real-time device queries (`/device/...`).
- **Configuration reads** are UX 2.0 feature reads (SD-WAN and SD-Routing service/transport profiles, per VPN/VRF or interface) and UX 1.0 policy-object reads. They include the feature-schema endpoints: 2 for BGP, 1 for multicast and 2 for IPv6 trackers. IPv6 splits into 14 UX 1.0 policy-object reads and 14 UX 2.0 tracker reads.
- **Read-only previews** are POST operations that only render configuration and save nothing: `get_ipv6_policy_object` with `preview_body` (4), the configuration/policy/topology group device previews (3) and the configuration/policy group variable fetches (2). They work with writes disabled.

#### UX 1.0 template types

The UX 1.0 template tools use vManage's generic feature-template API, so a template's type decides which tool may act on it; any other type is refused:

| Tools | Template types accepted |
|---|---|
| Routing and multicast template tools (7) | IOS XE: `cisco_bgp`, `cisco_ospf`, `cisco_ospfv3`, `eigrp`, `cedge_igmp`, `cedge_pim`, `cedge_multicast`. vEdge: `bgp`, `ospf`, `igmp`, `pim`, `multicast` |
| CLI add-on template tools (5) | `cli-template` |

### Live tests

`test:control-plane` and `test:ux2` are regression tests against a lab Manager: each prints one PASS/FAIL line per call (with timings for `test:ux2`) and exits non-zero on any failure.

`verify:api` calls every read operation that needs no IDs or input through the real MCP server, then every dedicated read tool (looking up a real configuration group, profile and template first). It records each result in [API_COVERAGE.md](API_COVERAGE.md) and [api_coverage.csv](api_coverage.csv). The reports replace device IDs and sampled group, profile and template names with placeholders such as `<edge>` and `<config-group>`, so they can be published. It sends many calls, so run it against a lab Manager.

Results on Catalyst SD-WAN Manager 26.2.1:

| Item | Result |
|---|---|
| Operations in the spec | 4,128 (2,392 read / 1,672 write / 64 blocked) |
| Read operations live-tested (`verify:api`) | 1,261: 1,113 returned data, 148 errors from the Manager or lab (feature not configured, query body required, provider-only role) |
| Read tools (`verify:api`, server 1.0.1) | 113 / 119 verified live. The 6 that need IDs were run by hand: 4 passed; `get_routing_template` and `get_cli_template` had nothing to read (no UX 1.0 routing or CLI templates on the lab) and are covered offline |
| Monitoring tools (`test:monitoring`, server 1.3.0, `<edge>`, `<controller>`) | 701 calls (514 views, 187 statistics operations), 4 in parallel, 13.4 min. 614 returned data (543, plus 71 more when the non-ok calls were rerun with an aggregation block, a page `count` and start/end dates). 0 failed in the server. 48 Manager or device errors: 21 for features this lab lacks (NFVIS/CSP and VM views on a C8000V, EIOLTE cellular, Cloud OnRamp for SaaS applications), 23 for query documents the test cannot guess per dataset, 4 HTTP 500 from the Manager itself (`device-group-devices`, `device-group-map-links`, `stats-process-status`, `approute-tloc`). 34 views need an ID or name from the fabric (alarm UUID, NWPI task, approute `type`, ...); spot checks with real values returned data. 5 `tools-*` views (netstat, ss, nslookup, realtimeinfo, netfilter) timed out at 120 s on this lab, as `verify:api` recorded for realtimeinfo before. Median call 3.6 s, p95 5.9 s (time spent in the Manager and device) |
| Regression (`test:control-plane`, `test:ux2`, server 1.3.0) | All checks passed (42/42 control plane; UX 2.0, fabric-wide and validation suite) |
| Write tools (41) | Verified live only up to the write gate (writes disabled on the lab); their method, path and body are checked offline |
| `test:control-plane` | 42 / 42 passed (39 live calls + 3 input-validation checks) |
| `test:ux2` | 53 / 53 passed: UX 2.0 groups, profiles and preview, 6 parallel real-time calls, synced data, response shaping, fabric-wide sweeps cross-checked against per-device tools, error handling |

To try individual tools interactively, use the MCP Inspector:

```bash
npx @modelcontextprotocol/inspector node /absolute/path/to/build/index.js
```

Set `VMANAGE_ALLOW_WRITE=true` in the environment the Inspector passes to the server to see the write tools as well.

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `ETIMEDOUT ... read` or the server hangs on start | Project is in a cloud-synced folder whose files were moved to the cloud. Run `npm run deploy` and point the client at `~/mcp-servers/catalyst-sdwan-mcp/build/index.js`. |
| `Cannot reach vManage at <host>:443 (ETIMEDOUT)` | No network path to the Manager (often a disconnected VPN). The server gives up after 10 s instead of hanging. Spec-based tools keep working from the cached spec. |
| A tool is missing or behaves like an old version | The client is starting a different copy of the server. Check every config the client reads: for OpenCode, both the project `opencode.json` and the global `~/.config/opencode/opencode.json(c)`. |
| Calls take ~2 s each | That is the Manager's own response time per request, even on a reused connection. Prefer the combined tools (`get_ux2_overview`, `list_feature_profiles`), which run their requests in parallel, and use `fields`/`filter` to keep responses small. Set `VMANAGE_LOG_TIMING=true` to see per-call durations. |
| `... Retrying the connection in N s.` | The previous call found vManage unreachable, so calls fail immediately for 10 s instead of each waiting for a timeout. Restore connectivity and retry. |
| `vManage did not respond within N ms ... Raise VMANAGE_TIMEOUT_MS` / `VMANAGE_LIST_TIMEOUT_MS` | The message names the timeout that applied: real-time device queries use `VMANAGE_TIMEOUT_MS`, everything else `VMANAGE_LIST_TIMEOUT_MS`. Raise that one in `.env` and restart the server. |
| OpenChamber: *"This file still uses the OpenCode 1 format"* or "No MCP servers configured" | OpenCode 2 reads only `mcp.servers.<name>`. See [OpenChamber / OpenCode](#openchamber--opencode). |
| `VMANAGE_HOST environment variable is required` | `.env` is missing next to `build/` (after deploying, run `npm run deploy` again) or the client `env` is incomplete. |
| `JWT authentication failed: 400 ... Duration must be ... <= 1800` | Fixed in this version (token duration is 1800 s). Rebuild. |
| `JWT authentication failed` on older Managers | Set `VMANAGE_USE_JWT=false`. |
| `... is disabled: write operations need VMANAGE_ALLOW_WRITE=true` | Expected in read-only mode. Enable deliberately, then `npm run deploy` and restart the client. |
| `create_*` / `update_*` / `delete_*` / `deploy_group` tools are missing | They are listed only when `VMANAGE_ALLOW_WRITE=true`. Set it, then restart the MCP server. |
| `Configuration generation failed ... Unable to find resource` from a group preview | vManage could not render the group for that device, usually because the device is not associated with the group or is outside the topology group's rules. Check `get_group_rules` and the group's associated devices. |
| `NWHAR0005 ... Only Global network hierarchy node is allowed to configure network settings` | vManage 26.2 keeps network settings (Cyber Vision centers) only on the Global node. Omit `node`, or pass `node: "Global"`. |
| `"<name>" matches several nodes: ... Use the hierarchy path or node ID.` | Two nodes share that name. Pass the hierarchy path (for example `Global/EMEA/Lab`), the site ID or the node ID from `get_network_hierarchy`. |
| No tool to create, rename or delete a region, area or site | The 26.2 API has no such operation (the server refuses operations that are not in the spec). Change the hierarchy in the Manager GUI. |
| `Invalid data type IPv6Fib` from `get_ipv6_status` | IOS XE edges do not answer the `fib` view. Use `view: "routes"`. |
| `Unknown query parameter(s)` / `Missing required ...` | The call does not match the spec. Run `describe_api_operation` for the exact parameter names. |
| `get_ospf_process` returns no rows although OSPF is configured | Some IOS XE releases report nothing there for OSPF in a service VPN. Use `get_ospf_interfaces` or `get_ospf_neighbors`. |
| BGP or OSPF calls on one edge take 30–60 s | Real-time queries are answered by the device itself; a busy edge (high CPU) answers slowly. Narrow with `vpn_id`, `prefix` or `peer_addr`, or raise `VMANAGE_TIMEOUT_MS`. |
| `Template ... is a cisco_vpn template, not a routing or multicast ... template` | The routing and multicast template tools only act on BGP, OSPF, OSPFv3, EIGRP, IGMP, PIM and multicast templates. Use `list_routing_templates` to find their IDs. |
| `solution must be one of: sdwan` / `profile_type must be one of: service` on a multicast tool | vManage has UX 2.0 multicast features only in SD-WAN service profiles. |
| `profile_type must be one of: service` on an EIGRP tool | vManage has EIGRP features only in service profiles. Use the service profile of the site. |
| No RIP or RIPng tool | vManage 26.2 has no RIP/RIPng API. Configure them as CLI with `create_cli_addon` (UX 2.0) or `create_cli_template` (UX 1.0); find existing ones with `contains: "router rip"`. |
| `Template ... is a cisco_bgp template, not a CLI add-on (cli-template) template` | The CLI template tools only act on `cli-template` templates; use `list_cli_templates` for their IDs. |
| `global_vrf applies only to sd-routing transport profiles` / `... must be a feature ID (UUID)` | Check the scope arguments: `global_vrf` needs `solution: "sd-routing"` and `profile_type: "transport"`; feature, VPN and template IDs are UUIDs (from `get_*_config`, `get_feature_profile` or `list_routing_templates`). |
| `vManage API error 400` on a create or update | vManage rejected the body. Build it from `get_bgp_feature_schema` / `get_routing_template_schema`, or copy `name`, `description` and `data` from an existing feature returned by `get_bgp_config` / `get_ospf_config`. |
| `vManage API error 400 ... Empty query` | Statistics endpoints need a query body even when the spec marks it optional. See the statistics example above. |
| A Controller's OMP table seems to stop at about 4,000 routes, or a known route is missing | SD-WAN Manager's real-time limit (about 4,000 rows; 17.3.5 / 20.3.5 and later). The answer carries `manager_row_limit`. Read the table per `vpn_id`, or ask for the `prefix`; compare with `routes-received` in `get_omp_summary`. Needs 1.2.0: before, `vpn_id` and `prefix` were applied after the Manager's cut. See [Large OMP tables](#large-omp-tables-sd-wan-managers-row-limit) |
| `manager_filter: "ignored"` in an OMP routes answer | The Manager release returns rows that do not match `vpn-id` / `prefix`. The server still filters them, but a route beyond the Manager's limit cannot be read through the API on that release. Use `show omp routes` on the device |
| No IPv6 prefixes in `get_omp_routes` | The default `family` is `ipv4`. Pass `family: "ipv6"` or `"all"` (1.2.0) |
| `family must be one of: ipv4, ipv6, all` | Use one of those values |
| `truncated` in a response | The response was larger than the limit. Continue with `offset` set to `truncated.nextOffset`, summarize with `count_by`, or filter (for example `vpn_id`, `site_id`, `filter`) or lower `max_items`. For statistics `.../page` operations, `all_pages: true` follows the scroll pages up to `max_items` rows. |
| Node warns about `NODE_TLS_REJECT_UNAUTHORIZED` | Comes from your shell environment, not this server. Remove the variable if you don't need it. |
| `The TLS certificate of vManage … is not trusted (self-signed certificate)` | Pin the certificate: `npm run fingerprint`, check the value, set `VMANAGE_TLS_FINGERPRINT`. For an internal CA, set `VMANAGE_CA_FILE` instead. |
| `… does not match the pinned fingerprint` | The Manager's certificate changed (renewed or replaced), or the address reaches another server. Check, then update `VMANAGE_TLS_FINGERPRINT`. |

---

## Project structure

```text
src/
  index.ts                  # entry point: loads .env, starts stdio server
  server.ts                 # MCP tool definitions and handlers
  services/vmanageApi.ts    # HTTPS client (undici), JWT/session auth, retries, caching, generic request()
  services/apiCatalog.ts    # OpenAPI-driven catalog: search, describe, validated calls, path-to-operation matching, paging, access control
  services/monitoringCatalog.ts # monitoring and troubleshooting views (one per 26.2 API operation) and statistics datasets
  services/configReview.ts  # group previews: masks secrets in device configurations, sorts the review view
  services/configVariables.ts # template-to-group migration: maps template values onto group variables
  services/configDefects.ts # template-to-group migration: conversion defects and their fixes
  services/templateMigration.ts # template-to-group migration: value planning and the deploy_template_migration steps
  services/migrationStore.ts # deploy_template_migration state across restarts (masked) and per-device lock
  utils/config.ts           # environment configuration
scripts/
  deploy.mjs                # deploy runtime copy outside cloud-synced folders
  test-mock.mjs             # offline tests against a simulated vManage (npm test, CI)
  test-control-plane.mjs    # live regression test
  test-ux2.mjs              # live UX 2.0 / fabric-wide tools test
  verify-api-coverage.mjs   # full coverage run and report
  verify-monitoring.mjs     # monitoring/troubleshooting coverage against the bundled spec; regenerates the README inventory
docs/architecture/
  architecture.html         # interactive architecture diagram (open in a browser)
  architecture.json         # diagram source (Archify)
  architecture-light.png, architecture-dark.png  # static images shown in this README
.github/workflows/ci.yml    # build + offline tests on Node.js 20/22/24
.vscode/mcp.json            # VS Code MCP server registration
API_COVERAGE.md, api_coverage.csv   # last coverage report
Dockerfile, docker-compose.yml
```

---

## References

- [Cisco Catalyst SD-WAN Manager API](https://developer.cisco.com/docs/sdwan/overview/)
- [Authentication](https://developer.cisco.com/docs/sdwan/authentication/)
- [Device Real-Time Monitoring](https://developer.cisco.com/docs/sdwan/device-realtime-monitoring/)
- [SD-WAN Manager 26.2 API: Monitoring and Troubleshooting](https://developer.cisco.com/docs/sd-wan/26-2/api-reference-monitoring-and-troubleshooting-overview/)
- [SD-WAN Manager 26.2 API: Versioning and Deprecation](https://developer.cisco.com/docs/sd-wan/26-2/versioning-and-deprecation)
- [Model Context Protocol](https://modelcontextprotocol.io/)

## License

MIT. See [LICENSE](LICENSE).


