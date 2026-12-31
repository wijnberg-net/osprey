# Osprey

**Network visibility and troubleshooting for OSPF, IS-IS, EIGRP, BGP, MPLS, and EVPN**

Osprey brings topology, routing data, traffic measurements, and history into one
web interface. Use it to investigate outages, follow paths across routing domains,
and assess planned changes using the data available from your network. The same
answers are available to scripts and AI agents through a documented API.
Nothing is installed on routers, and Osprey does not advertise routes
through BGP or forward user traffic.

[Website](https://www.wijnberg.net/) ·
[Documentation](https://www.wijnberg.net/docs/) ·
[API documentation](https://www.wijnberg.net/api/) ·
[Download](https://github.com/wijnberg-net/osprey/releases/latest) ·
[Licensing](mailto:sales@wijnberg.net) ·
[Contact](#contact)

---

![Osprey topology workspace with device, multi-protocol link, traffic, and SSH panels open](assets/topology-workspace.png)

## Why Osprey

Investigating a routing change often means comparing CLI output from several
routers, matching timestamps, and working out which services were affected.
Osprey puts those observations on a shared topology and timeline, so engineers
can investigate the network without repeatedly assembling the same context.

Osprey collects OSPF and IS-IS link-state data through GRE adjacencies, SNMP,
or router exports using BGP-LS. It reads EIGRP topology tables through SNMP
and BGP routing updates through BMP. Path analysis uses protocol calculations
and per-router route evidence where available, with the method and limitations
shown alongside the result.

- **Assess a change before applying it.** Simulate link or device failures,
  adjust metrics, or fail a shared-risk link group (SRLG). Review predicted
  path changes, isolation, and congestion risk without touching the live network.
- **Investigate past events.** Use Time Travel to replay what was recorded,
  compare before and after, and inspect related incidents.
- **Follow paths across protocols.** Combine OSPFv2, OSPFv3, IS-IS, EIGRP,
  BGP and L2 information on one canvas, and trace a path to a device, address
  or prefix. Search the BGP paths received from all your BMP sources in one
  view instead of checking each router separately.
- **Keep VRFs and customers apart.** The same addresses, prefixes and router IDs
  can be used in several VRFs. Routers, BGP sessions, routes, paths, alerts and
  simulations are of one VRF and name it.
- **Use router-exported topology.** Where direct IGP collection is unavailable,
  BGP-LS provides exported topology through BMP or a direct BGP session.
  Device and link details show how each was learned: from a link-state
  database, an SNMP MIB or a router export.
- **Give an agent the network, not a guess.** An AI agent can look up the
  topology, follow a path, simulate a failure and explain an incident through a
  read-only API key. Answers say what they are based on, and what was not
  observed. See [For agents and automation](#for-agents-and-automation).
- **Connect routing changes with services.** Replay BGP path changes, compare
  two points on the AS Flow timeline, and inspect individual autonomous systems.
  Overlay MPLS tunnels, L3VPNs, VPWS/VPLS services and EVPN membership on the
  topology to see their recorded relationships and state.

### Follow a path across routing domains

The path panel presents forward and reverse paths as separate chains. Each
segment shows its routing domain, protocol instance and cost, and whether it is
resolved, inferred or unresolved. The same hops are highlighted on the canvas, so
the route explanation stays connected to the topology being investigated.

![Osprey route analysis showing forward and reverse paths across OSPFv2, BGP, and IS-IS routing domains](assets/route-path.png)

### How Osprey connects to your network

SNMP collectors read protocol tables, interface counters, and neighbor information.
BMP sources send BGP routing updates to Osprey. For direct BGP-LS collection,
Osprey initiates the BGP connection and receives link-state information. It sends
the messages needed to maintain that session, but **does not advertise routes**.

GRE collection forms an actual IGP adjacency. These collectors appear in the
link-state database and exchange protocol traffic; they are not invisible to
the network. OSPF collectors advertise high link costs, and IS-IS collectors set
the overload bit to discourage transit use. Osprey is an observer, not a packet
forwarder. Collection still requires appropriate router configuration and uses
management or control-plane resources. In OSPF areas using flood reduction,
adding a GRE recorder can restore periodic LSA refresh traffic.

Source availability matters. A populated map does not guarantee that every route,
address family, or historical interval is covered. Path details identify inferred
or unresolved sections where the available observations do not support an answer.

---

## Download & install

Grab the latest `.deb` from the
[Releases page](https://github.com/wijnberg-net/osprey/releases/latest), verify it,
and install:

```bash
# Download the latest release + checksum
curl -LO https://github.com/wijnberg-net/osprey/releases/latest/download/osprey_amd64.deb
curl -LO https://github.com/wijnberg-net/osprey/releases/latest/download/SHA256SUMS

# Verify integrity
sha256sum -c SHA256SUMS

# Install with PostgreSQL, NATS, and nginx as dependencies
sudo apt install ./osprey_amd64.deb
```

Migrations run automatically, all services start under systemd, and a self-signed
TLS certificate is generated on first install. Open **https://your-server/** and log
in with the admin account created during setup.

**Supported platforms:** Debian 12+, Ubuntu 24.04+. Runs on bare metal, Proxmox LXC
(privileged and unprivileged), and VMs.

### Free evaluation

All features, up to 64 devices, no time limit, no license key required.
Monitoring more devices requires a paid license; devices already monitored stay
monitored when the limit is reached, and removing a device frees a slot. Paid
licenses include a 30-day grace period for exceeding the device limit or
reaching expiry. To upgrade, upload a license key in the web UI. For
Professional or Enterprise licensing, contact **[sales@wijnberg.net](mailto:sales@wijnberg.net)**.

## For agents and automation

What an engineer looks up in Osprey, a script or an AI agent can ask over the API:
which routers border an area, what a link failure would cut off, why a path runs as
it does, what changed last night, and which devices do not answer SNMP.

- **Read-only by default.** A new key reads and changes nothing. You can limit it
  to certain networks, and decide whether it may also run analyses. No key can
  configure a router.
- **Answers that say what they rest on.** Osprey reports when data is old, when a
  source was not heard and when nothing was checked, so that "no problems found" is
  not confused with "nobody looked". A question it cannot answer exactly is refused.
- **Analysis included.** Paths, computed routing tables, failure simulations and
  the dependency report run on the server; an agent does not have to rebuild
  the network from raw tables.
- **An agent can keep Osprey itself in order.** With the *manage grant* it adds and
  corrects poll targets and recorders, plans maintenance and acknowledges alerts,
  in its own networks only. This is off until an administrator allows it.

Create a key under **Admin > Users & Security > API Keys**, and start here:

```bash
# What does this installation offer?
curl -H "X-API-Key: $OSPREY_API_KEY" https://your-server/api/v1/capabilities

# Which networks are there?
curl -H "X-API-Key: $OSPREY_API_KEY" https://your-server/api/v1/networks

# Which routers do something else than their protocols say?
curl -H "X-API-Key: $OSPREY_API_KEY" \
  "https://your-server/api/v1/networks/<network-id>/route-deviations"
```

| For | Read |
|---|---|
| A first integration | [API & Integrations](https://github.com/wijnberg-net/osprey/wiki/API-and-Integrations) |
| An agent, reading | [`agent-catalog.json`](https://www.wijnberg.net/api/v1.6.3/agent-catalog.json): the 88 operations in short form |
| An agent that manages discovery | [Agent guide](https://www.wijnberg.net/api/v1.6.3/agent-guide.html) and [`openapi-manage.json`](https://www.wijnberg.net/api/v1.6.3/openapi-manage.json) |
| Generating a client | [`openapi.json`](https://www.wijnberg.net/api/v1.6.3/openapi.json): 69 reads and 19 analyses |
| Everything | [API reference for 1.6.3](https://www.wijnberg.net/api/v1.6.3/) · [older editions](https://www.wijnberg.net/api/) |

Your own installation serves the same reference at `/api-reference/`.

---

## Protocol support

| Protocol   | Discovery method   | Capabilities |
|------------|--------------------|--------------|
| **OSPFv2** | GRE adjacency, SNMP, BGP-LS | LSDB inspection (GRE), SPF, inter-area and external routes; interface traffic through SNMP |
| **OSPFv3** | GRE adjacency, SNMP, BGP-LS | LSDB inspection (GRE), IPv6 and IPv4 topology and path analysis (RFC 5838 address families) |
| **IS-IS**  | GRE adjacency, SNMP, BGP-LS | LSDB inspection (GRE, including Cisco IOS), CLNS/IPv4/IPv6 path analysis, SR-MPLS and SRv6 advertisements, multi-area discovery from a single seed with per-area recorders |
| **EIGRP**  | SNMP (CISCO-EIGRP-MIB) | IPv4/IPv6 neighbors, interfaces and topology tables (classic and named mode, per VRF and AS), observed metrics and next hops, adjacency-loss alerts. Cisco only; no EIGRP adjacency required |
| **BGP**    | BMP (RFC 7854)      | Router-selected routes (Loc-RIB) or received routes before or after policy, candidate paths, ADD-PATH, advertised-prefix counts, peer state, historical replay and AS Flow animation |
| **BGP-LS** | BMP or direct BGP session (RFC 9552) | Router-exported topology with source attribution, SRv6 SIDs and SR-policy candidate paths; direct collection takes precedence, and incomplete exports are reported instead of shown as topology |
| **EVPN**   | BMP (RFC 7854)      | EVPN routes (RFC 7432), E-LAN & EVPN-VPWS instances (VXLAN or MPLS), member PEs with MAC/IP counts, Ethernet segments, MAC-mobility & PE-loss detection |
| **MPLS**   | SNMP (MPLS-TE / L3VPN / PW MIBs) | TE tunnels (RFC 3812), L3VPNs grouped by VRF and route-target data (RFC 4364 / 4382), VPWS connections and VPLS instances from pseudowire data (RFC 5601) |
| **L2**     | SNMP (LLDP/CDP)     | Switch adjacencies, neighbor-based discovery, overlay on IGP topology |

What Osprey can show depends on the source, device software and enabled router
features: a BGP-LS export is not a complete raw LSDB, BMP shows the routes its
exporters send, and not every device exposes every table or address family.
IS-IS IPv6 path analysis requires a shared topology; separate MT-IS-IS
topologies are not supported.

### Tested platforms

What Osprey reads from each platform, tried in our lab, mostly with virtual
images. Another model, version or configuration can give more or less.

| Platform | Protocol tables over SNMP | GRE recorder | BMP | BGP-LS |
|---|---|---|---|---|
| **Cisco IOS / IOS-XE** | OSPFv2, OSPFv3, IS-IS, EIGRP | OSPFv2, OSPFv3, IS-IS | yes | IOS-XE |
| **Cisco IOS-XR** | OSPFv2, OSPFv3, IS-IS | — | yes, with Loc-RIB | yes |
| **Cisco NX-OS** | OSPFv2, OSPFv3, EIGRP | OSPFv2, OSPFv3, IS-IS | yes | yes, from IS-IS |
| **Juniper Junos** | OSPFv2, OSPFv3, IS-IS | OSPFv2, OSPFv3, IS-IS | yes | yes |
| **Arista EOS** | OSPFv2, OSPFv3 | OSPFv2, OSPFv3, IS-IS | yes | yes |
| **Huawei VRP** | OSPFv3 | OSPFv2, OSPFv3, IS-IS | yes | yes |
| **MikroTik RouterOS** | — | OSPFv2, OSPFv3, IS-IS | — | — |
| **FRR** | OSPFv2, OSPFv3 | OSPFv2, OSPFv3, IS-IS | yes, with Loc-RIB | yes |
| **IP Infusion OcNOS** | OSPFv2, OSPFv3, IS-IS | — | — | yes |
| **OPNsense** (FRR plugin) | OSPFv2, OSPFv3 | OSPFv2, OSPFv3 | — | — |
| **Palo Alto PAN-OS** | — | OSPFv2, OSPFv3 | — | — |
| **BIRD** | — | OSPFv2, OSPFv3 | yes | — |

Nokia SR Linux, Aruba AOS-CX and FreeBSD are recognised with their version. A
router that gives little by itself is still on the map when another router of its
area is read.

---

## Features

### Topology visualization

- Interactive canvas with area coloring, vendor icons, and real-time updates
- Three built-in icon packs with area coloring, including Osprey 3D icons that show device roles
- Area-cloud overview for large multi-area topologies, expandable in place to drill down
- Desktop-style panel manager: compare devices and links side-by-side without losing context
- Multi-protocol link merge: OSPFv2, OSPFv3, IS-IS, and EIGRP on the same wire shown as one edge with per-protocol detail
- L2 overlay: LLDP/CDP switch adjacencies rendered alongside IGP topology
- VRFs kept apart: two customers with the same router ID are two routers, each with
  the name of its VRF
- Device and link details show whether information came from a link-state database, SNMP, or a router export
- Export to Visio (.vsdx), PNG and SVG, with support for curved links, labels and area boundaries; import vendor stencil packs for device icons
- Multiple visual themes, including dark, high contrast, and Gruvbox
- Responsive layout for phones and tablets; the desktop layout is unchanged

### Traffic monitoring

- SNMP v2c/v3 polling: per-interface utilization, errors, bandwidth, vendor detection
- On-demand 10-second boost polling when inspecting a link
- Traffic report: load, volume and errors of every port over a day, a week, a month or a year
- Configured and working state of every port
- Traffic graphs with hourly history and 24h, 7d and 30d viewing windows
- Congestion and error alerting with sustained-sample filtering

### Route analysis

- **Hop-by-hop route analysis.** Follow each router's own route decision where
  per-router data is available, with a labeled shortest-path fallback where
  supported. Hop details show metrics, route types and installed equal-cost next
  hops where known. This is routing analysis, not a packet-delivery test.
- **Trace to an address or prefix.** Ask for the path to an IPv4 or IPv6 address
  or prefix. Without an exact route, Osprey answers with the most specific route
  that contains the address and labels it as a longest match.
- **Cross-domain paths.** Connect IGP segments across autonomous systems and
  tenants using BGP. Each segment shows its cost and whether the transition is
  resolved, inferred or unresolved; partial paths are marked as such.
- Shortest-path computation with the full equal-cost path set and asymmetric-routing detection
- IS-IS address-family selector with separate path views; CLNS displays System IDs and NETs
- SR-MPLS label-stack computation (RFC 8667)
- **SRv6 observations and local repair analysis.** Inspect advertised capabilities,
  locators and End/End.X SIDs. For live IS-IS areas, calculate local failure
  alternatives and bind repair instructions to advertised SIDs where possible.
  Missing or ambiguous evidence is explained, and results describe advertised
  repair options rather than installed TI-LFA state.
- **Installed against computed routes.** Osprey reads the routing table of each
  router once a day and names the routes that differ from what the protocols say,
  such as a static route that overrules the IGP.
- Per-router routing table with step-by-step cost explanation
- BGP prefix search (exact, longest-match, covered) with CSV export
- SPF tree visualization from any device with cost annotations

### BGP analysis

- Search received routes across all BMP sources, including candidate paths,
  ADD-PATH and best-path selection. Per source, record the router's own selection
  (Loc-RIB) or its received routes before or after import policy; when Osprey
  infers the selection, it says so. Each VRF of a router can have a BMP target of
  its own.
- Explore the AS Flow graph, replay changes and compare two points in time.
  Per-AS details include route share, churn, primary and backup dependencies,
  exit routers and session health.
- Replay a prefix's best-path history to follow exit changes and session events.
- Assess hot-potato exit changes and peer-failure impact at any recorded time.
- **BGP security findings.** Check received paths for multiple origins, a
  more-specific prefix under another origin's covering prefix, and paths already
  containing your own AS. Each finding names the sessions that supplied it, and
  the report says when its coverage is incomplete. Findings are observations to
  investigate, not automatic hijack verdicts.
- **Route-origin validation.** Import an RPKI/ROA authorization set to label
  received paths valid, invalid or unknown under RFC 6811, including historical
  candidates at their recorded authorization state. Osprey does not run an RTR
  service.
- Peer session monitoring via BMP with up/down history, per-target prefix counts
  and advertised-prefix (Adj-RIB-Out) counts

### SR-policy observations

Inspect router-exported SR-policy candidate paths through BGP-LS over BMP or a
direct BGP-LS session. Compare headend, endpoint, color, preference and ordered
SID lists, and highlight the nodes they match in the source's routing domain;
unknown and ambiguous SID owners are identified. Policies are shown as
advertised, not as installed forwarding state.

### MPLS & EVPN service visibility

- **MPLS-TE tunnels:** inspect head, transit and tail roles, administrative and
  operational state, and a headend-to-tailend connection on the canvas.
- **L3VPNs:** group per-PE VRFs by route-target relationships, with full-mesh or
  hub-and-spoke classification and site roles.
- **VPWS and VPLS:** discover pseudowires through standard or supported Cisco
  MIBs and combine their endpoints into services. A VPWS connection is marked
  incomplete when its far end is not observed. VPLS shows full, partial or unknown
  mesh coverage. Both have service panels and topology overlays.
- **EVPN:** discover E-LAN and EVPN-VPWS instances from BMP, using VXLAN or MPLS.
  Duplicate observations from route reflectors are combined. Inspect member PEs,
  per-PE MAC/IP counts, Ethernet Segments and devices outside the current map.
- **EVPN changes:** correlate MAC-mobility and PE-loss symptoms with device or
  link incidents. Detection distinguishes MAC moves from all-active multihoming
  and limits event bursts.
- **Service overlays:** highlight member PEs and their relationships, using mesh
  or hub-and-spoke layouts where supported. The display distinguishes complete,
  partial and unavailable observations. Membership links show control-plane
  relationships, not packet paths.
- **Controlled discovery:** MPLS discovery is enabled per network and is off by
  default; capability checks limit which tables are walked. Tunnel, VRF and
  pseudowire changes feed incident correlation as symptoms.

### Failure simulation

- Simulate link failures, node removals, metric changes, hypothetical links/routers, SRLG failures
- Cross-domain scenarios keep the BGP-linked path and apply changes to the
  affected link-state segments. For EIGRP, Osprey uses a surviving installed
  next hop when one exists and reports when none does; it does not model a new
  DUAL calculation.
- Traffic-shift impact analysis with congestion-risk classification
- Batch assessment: iterate all links or nodes, surface only failures that cause isolation
- Shareable scenarios with undo/redo, applicable to historical snapshots via time travel

### History and diagnostics

- Time Travel with playback controls and timeline scrubber, bounded by the configured snapshot retention window
- Topology Diff: compare two points in time with an added/removed/changed summary
- Incident-correlation engine: related events grouped with inferred root causes
- LSDB browser with LSA headers, age indicators, and Options-flag decoding
- Diagnostic reports: timer consistency, MTU mismatch, congestion trends, routing stability, single points of failure and dependencies, judged for each VRF
- **External OSPF defaults.** Filter stored external advertisements to `0.0.0.0/0`
  and `::/0`, grouped by process and Type 5/7 metric type, with advertiser counts
  and when each was last observed.

### Administration

- Enterprise sign-on with OpenID Connect, LDAP / Active Directory and SAML 2.0;
  SCIM 2.0 user provisioning and TOTP two-factor authentication for local and
  directory accounts
- Role-based access control (admin, engineer, operator)
- Browser-based SSH/Telnet terminal with admin-enabled session recording,
  encrypted at rest on standard package installations, and audit logging
- Alert rules with Slack, Teams, email, and webhook notifications
- Maintenance windows for scheduled alert suppression
- SNMP credential profiles with per-network overrides and fallback credentials
- Database backup and restore that is whole or not at all: a file is checked in full
  before the database is touched
- Audit logging, encrypted credential storage, license management
- Update notification with a built-in check for newer releases

Validate sign-in, role mapping and provisioning with your identity provider
before rollout.

The update check also reports device/link counts, protocols and evaluation status
to wijnberg.net once per browser page load; clicking the website logo shares the
same summary. Blocking browser connections to wijnberg.net disables the automatic
check and reporting. See our [privacy policy](https://www.wijnberg.net/privacy/).

---

## Architecture

A single binary runs five services under `osprey.target`:

```mermaid
graph TD
    R[Routers & Switches]

    CM["Collector Manager\nGRE · SNMP discovery"]
    BS["BMP Server\nBGP · EVPN · BGP-LS"]
    SP["SNMP Poller\ninterfaces · counters · services"]
    N["Event bus\nheartbeats · updates"]
    E["Engine\nSPF · diff · correlation"]
    PG[("PostgreSQL\ntopology · events")]
    A["API\nREST · WebSocket"]
    W["Web UI"]

    R -- GRE/SNMP --> CM
    R -- BMP / BGP-LS --> BS
    R -- Enrichment --> SP
    CM --> N
    BS --> N
    SP --> N
    N --> E
    E --> PG
    SP --> PG
    PG <--> A
    A -- HTTPS / WSS --> W
```

The diagram shows the main collection and presentation paths. Collectors publish
topology observations through NATS for the engine to process and store. SNMP
enrichment also writes interface, neighbor and service data directly to PostgreSQL.
The API reads stored data, handles configuration changes and streams live updates
to the browser. Services also use the database for configuration and operational
state; the diagram does not show every control or notification message.

PostgreSQL is the primary datastore. NATS carries messages between services.
The installation does not require a JVM, Elasticsearch or a graph database.

## Scale

Capacity depends on device and interface counts, route volume, update frequency,
retention settings and server resources. How smoothly a topology can be explored
also depends on the number of visible elements and labels, the display and the
client hardware. Use area views to focus on the part of a large network you are
investigating, and size an installation against its intended workload.

SNMP counter polling defaults to five-minute intervals, with configurable
per-target overrides. Interface discovery defaults to a six-hour cycle.
Shorter intervals provide more frequent observations at a higher collection cost.

---

## Documentation

The [documentation](https://www.wijnberg.net/docs/) covers installation, topology
views, reports, simulation, administration and troubleshooting. Start there for
router configuration requirements and guidance on interpreting collected data.

---

## Contact

Osprey is built by Michel Wijnberg. Connect on
[LinkedIn](https://www.linkedin.com/in/michel-wijnberg) to get in touch or to
see who is behind the product.

- **Licensing and commercial questions:** [sales@wijnberg.net](mailto:sales@wijnberg.net)
- **Bug reports and feature requests:** [open an issue](https://github.com/wijnberg-net/osprey/issues/new/choose)
- **Security reports:** see [SECURITY.md](SECURITY.md), never in a public issue

---

## License

Proprietary. Copyright © 2025–2026 Michel Wijnberg. All rights reserved. See
[LICENSE](LICENSE) and the full terms at
[www.wijnberg.net/terms](https://www.wijnberg.net/terms/). For evaluation and
commercial licensing, see [Free evaluation](#free-evaluation).

The distributed binary includes third-party open-source components under their
respective licenses; see [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

<details>
<summary>Protocol references</summary>

**OSPF**: RFC 2328 (v2), RFC 5340 (v3), RFC 5838 (OSPFv3 address families), RFC 5709 (HMAC-SHA authentication), RFC 7474 (manual-key security extension).
**IS-IS**: ISO 10589, RFC 1195, RFC 5301 (hostname), RFC 5303 (3-way), RFC 5305 (TE), RFC 8667 (SR-MPLS).
**BGP/BMP**: RFC 4271 (BGP-4), RFC 4760 (MP-BGP), RFC 6793 (4-byte ASN), RFC 7854 (BMP), RFC 7911 (Add-Path), RFC 8654 (Extended Messages), RFC 8671 (BMP Adj-RIB-Out), RFC 9069 (BMP Loc-RIB), RFC 9552 (BGP-LS).
**EVPN**: RFC 7432 (BGP MPLS-Based Ethernet VPN), RFC 8214 (EVPN-VPWS), RFC 8365 (network virtualization overlays / VXLAN).
**MPLS**: RFC 3812 (TE MIB), RFC 4364 (BGP/MPLS IP VPNs), RFC 4382 (L3VPN MIB), RFC 5601 (PW-STD-MIB).
**RPKI**: RFC 6482 (ROA), RFC 6811 (origin validation), RFC 6483 (validation semantics, including AS0 ROAs).
**AS0 in BGP**: RFC 7607 (handling AS number zero in BGP messages).
**L2**: IEEE 802.1AB (LLDP), Cisco CDP.

</details>
