<!-- ===================================================================== -->
<!--  LEMURADAM // ALERON SOFTWARE // OPERATOR PROFILE                      -->
<!--  render target : github.com dark (#0d1117)                             -->
<!--  assets        : ./assets/*.svg  (self-hosted, no third-party banners) -->
<!-- ===================================================================== -->

<div align="center">

<img src="./assets/header-banner.svg" width="100%" alt="LEMURADAM // Network Engineering & Infrastructure Telemetry"/>

<br/>

<a href="https://github.com/Lemuradam"><img src="https://img.shields.io/badge/OPERATOR-LEMURADAM-00f0ff?style=for-the-badge&labelColor=0d1117" alt="operator"/></a>
<img src="https://img.shields.io/badge/BRAND-ALERON_SOFTWARE-ff0055?style=for-the-badge&labelColor=0d1117" alt="brand"/>
<img src="https://img.shields.io/badge/STATUS-ONLINE-00f0ff?style=for-the-badge&labelColor=0d1117" alt="status"/>
<img src="https://img.shields.io/badge/VECTOR-NETWORK_ENGINEERING-ff0055?style=for-the-badge&labelColor=0d1117" alt="vector"/>
<a href="https://github.com/Lemuradam?tab=followers"><img src="https://img.shields.io/github/followers/Lemuradam?style=for-the-badge&label=LINKED_NODES&labelColor=0d1117&color=00f0ff&logo=github&logoColor=00f0ff" alt="followers"/></a>

<br/><br/>

<a href="#0x01--system_manifest"><kbd>&nbsp;0x01 // MANIFEST&nbsp;</kbd></a>&nbsp;
<a href="#0x02--network__infrastructure_topology"><kbd>&nbsp;0x02 // TOPOLOGY&nbsp;</kbd></a>&nbsp;
<a href="#0x03--deployed_operations"><kbd>&nbsp;0x03 // OPERATIONS&nbsp;</kbd></a>&nbsp;
<a href="#0x04--hardware__robotics_lab"><kbd>&nbsp;0x04 // HW_LAB&nbsp;</kbd></a>&nbsp;
<a href="#0x05--technical_arsenal"><kbd>&nbsp;0x05 // ARSENAL&nbsp;</kbd></a>&nbsp;
<a href="#0x06--live_telemetry"><kbd>&nbsp;0x06 // TELEMETRY&nbsp;</kbd></a>

<br/><br/>

<img src="./assets/system-status.svg" width="860" alt="system status terminal: NETWORKING // TELEMETRY // DEV"/>

<br/>

<sub><code>// hospital-grade infrastructure by day. packets, telemetry and modular frameworks by night.</code></sub>

</div>

<br/>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 0x01 // SYSTEM_MANIFEST

```bash
lemuradam@aleron-noc:~$ whoami
lemuradam
lemuradam@aleron-noc:~$ uname -a
AleronOS 0x4C454D field-ops #24x7 SMP hospital-grade x86_64 network/infra/dev
lemuradam@aleron-noc:~$ cat /etc/operator.d/manifest.yml
```

```yaml
# /etc/operator.d/manifest.yml
operator:
  name:    "Mehmet Mücahit Koç"
  alias:   "Lemuradam"
  brand:   "Aleron Software"
  status:  ONLINE

role:
  current: "Full-time Field IT Technician // hospital-grade infrastructure"
  primary_vector: network_engineering
  trajectory:
    from: software_development        # retained as a strong side craft
    to:   network_engineering         # active, deliberate transition
  domains:
    - enterprise_it_infrastructure
    - packet_analysis
    - cybersecurity
    - telemetry_and_monitoring

runtime:
  environment: healthcare // 24x7 clinical operations
  managed_assets:
    compute:   "HPE servers via iLO // 5-node NOC monitoring"
    storage:   "Synology DSM NAS"
    routing:   "MikroTik RouterOS // Winbox"
    wireless:  "Ubiquiti UniFi access points"
    endpoints: "Windows OS deployments"
    clinical:  ["Meddata HBYS", "ZKR nurse call", "E-Nabız integrations"]
    print:     ["Zebra ZC100", "Zebra ZD220", "Zebra GC420t", "Kyocera ECOSYS", "Brother"]

side_craft:
  languages:       [Lua, C#, PHP, Python, JavaScript, Node.js, Flutter]
  game_frameworks: [FiveM, RedM, "Garry's Mod", "s&box"]
  hardware_rnd:    [ESP32-S3, "Raspberry Pi 4", OLED, "local LLM voice"]

security:
  practice:   [ip_subnetting, wireshark, tryhackme]
  disclosure: responsible        # see 0x02 // SEC_LOG
```

```bash
lemuradam@aleron-noc:~$ ps -eo pid,pri,stat,cmd --sort=-pri | head -8
PID    PRI   STAT    CMD
0x01   HIGH  R       network-engineering.d    # subnetting · routing · switching · wireshark
0x02   HIGH  R       infra-ops.d              # hospital NOC · iLO · NAS · endpoints · print fleet
0x03   MED   R       telemetry.d              # dashboards · env sensors · uptime
0x04   MED   R       secops.d                 # tryhackme · packet forensics · disclosure
0x05   MED   S       aleron-dev.d             # php · flutter · node — wakes on demand
0x06   LOW   R       cfx-frameworks.d         # fivem / redm modular cores
0x07   LOW   R       robotics-lab.d           # esp32-s3 · pi 4 · companion bot
```

<img src="./assets/divider.svg" width="100%" alt=""/>

## 0x02 // NETWORK_&_INFRASTRUCTURE_TOPOLOGY

> `// logical view · sanitized · segment names illustrative · no production addressing disclosed`

```text
                                  ┌───────────────────────────────┐
                                  │        ISP // WAN UPLINK      │
                                  └───────────────┬───────────────┘
                                                  │
                                  ┌───────────────▼───────────────┐
                    Winbox ──────►│   MikroTik RouterOS // EDGE   │
                    mgmt          │   routing · firewall · DHCP   │
                                  └───────────────┬───────────────┘
                                                  │  core / distribution
        ┌───────────────────┬─────────────────────┼─────────────────────┬───────────────────┐
        │                   │                     │                     │                   │
┌───────▼────────┐ ┌────────▼────────┐  ┌─────────▼────────┐  ┌─────────▼────────┐ ┌────────▼────────┐
│ SEG::SERVERS   │ │ SEG::CLINICAL   │  │ SEG::WIRELESS    │  │ SEG::ENDPOINTS   │ │ SEG::PRINT      │
│                │ │                 │  │                  │  │                  │ │                 │
│ HPE iLO  ×5    │ │ Meddata HBYS    │  │ UniFi APs        │  │ Windows deploys  │ │ Zebra ZC100     │
│ Synology DSM   │ │ E-Nabız link    │  │ controller-      │  │ imaging · drivers│ │ Zebra ZD220     │
│                │ │ ZKR nurse call  │  │ adopted          │  │ user support     │ │ Zebra GC420t    │
└───────┬────────┘ └─────────────────┘  └──────────────────┘  └──────────────────┘ │ Kyocera ECOSYS  │
        │                                                                          │ Brother         │
        │  OOB health                                                              └────────┬────────┘
        ▼                                                                                   │ faults
┌──────────────────────────────────────────────────────────────────┐                        ▼
│  MONITORING PLANE // ALERON-NOC                                  │       ┌─────────────────────────────┐
│  ├── OP-01  iLO 5-server dashboard ◄── hardware health · uptime  │       │ OP-03  printer & SLA        │
│  └── OP-02  ESP32-S3 env node      ◄── server-room temp · RH     │       │ fault-tracking (intranet)   │
└──────────────────────────────────────────────────────────────────┘       └─────────────────────────────┘
```

<table>
  <thead>
    <tr><th align="left">LAYER</th><th align="left">SYSTEMS</th><th align="left">TOOLING</th><th align="left">OPS SURFACE</th></tr>
  </thead>
  <tbody>
    <tr><td><code>L3 // EDGE</code></td><td>MikroTik RouterOS</td><td>Winbox</td><td>routing · firewall rules · DHCP · address planning</td></tr>
    <tr><td><code>L2 // ACCESS</code></td><td>Ubiquiti UniFi APs</td><td>UniFi controller</td><td>adoption · SSID policy · coverage</td></tr>
    <tr><td><code>COMPUTE</code></td><td>HPE servers (×5)</td><td>iLO · OP-01 dashboard</td><td>hardware health · power state · uptime</td></tr>
    <tr><td><code>STORAGE</code></td><td>Synology DSM NAS</td><td>DSM</td><td>volumes · shares · backup targets</td></tr>
    <tr><td><code>CLINICAL</code></td><td>Meddata HBYS · ZKR nurse call · E-Nabız</td><td>vendor consoles</td><td>clinical uptime · integration health</td></tr>
    <tr><td><code>ENDPOINT</code></td><td>Windows workstations</td><td>deployment images</td><td>OS rollout · drivers · user support</td></tr>
    <tr><td><code>PRINT</code></td><td>Zebra · Kyocera · Brother</td><td>OP-03 SLA tracker</td><td>label / wristband printers · MFPs · fault SLAs</td></tr>
  </tbody>
</table>

<details>
<summary><b><code>SEC_LOG // SECURITY_LAB_&_RESPONSIBLE_DISCLOSURE</code></b> — expand</summary>

<br/>

**Practice stack** — IP subnetting drills, Wireshark packet analysis, TryHackMe rooms.

```bash
# subnetting drill — carve a /24 into four /26 segments
$ ipcalc 10.20.30.0/26
Network:   10.20.30.0/26
Netmask:   255.255.255.192 = 26
Broadcast: 10.20.30.63
HostMin:   10.20.30.1
HostMax:   10.20.30.62
Hosts/Net: 62
```

```text
# wireshark // display filters kept on the bench
tcp.flags.syn == 1 && tcp.flags.ack == 0     # connection attempts / scan behaviour
tcp.analysis.retransmission                  # lossy links, congested uplinks
dns && !dns.flags.response                   # outbound DNS queries only
dhcp                                         # lease negotiation (DORA)
http.request.method == "POST"                # cleartext form submissions
```

**Disclosure record**

```text
ADVISORY-ID   : LMR-SEC-001
CLASS         : CWE-489 // Active Debug Code
TARGET        : [REDACTED] — production Django deployment
FINDING       : settings.DEBUG = True reachable from the public internet
EXPOSURE      : full tracebacks · settings metadata · URL routing map on 404
ACTION        : reported privately to the owner — no exploitation, no data retained
POLICY        : responsible disclosure
```

</details>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 0x03 // DEPLOYED_OPERATIONS

<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">OPERATION</th>
      <th align="left">DOMAIN</th>
      <th align="left">CORE</th>
      <th align="left">STATE</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><code>OP-01</code></td><td><b>HPE iLO 5-Server NOC Dashboard</b></td><td>infra telemetry</td><td>iLO · web dashboard</td><td><code>[PRODUCTION]</code></td></tr>
    <tr><td><code>OP-02</code></td><td><b>ESP32-S3 Environmental Telemetry</b></td><td>IoT // server room</td><td>ESP32-S3 · DHT11 / DHT22</td><td><code>[DEPLOYED]</code></td></tr>
    <tr><td><code>OP-03</code></td><td><b>Intranet Printer &amp; SLA Fault-Tracking</b></td><td>internal tooling</td><td>PHP · MySQL</td><td><code>[PRODUCTION]</code></td></tr>
    <tr><td><code>OP-04</code></td><td><b>Harbi Parça</b></td><td>startup // automotive parts</td><td>mobile · Halkbank NestPay vPOS</td><td><code>[LIVE // PLAY + APP STORE]</code></td></tr>
    <tr><td><code>OP-05</code></td><td><b>HarbiQR</b></td><td>startup // restaurant SaaS</td><td>cloud · QR ordering</td><td><code>[LIVE]</code></td></tr>
    <tr><td><code>OP-06</code></td><td><b><code>rqm_core</code></b></td><td>game server framework</td><td>Lua · NUI · FiveM</td><td><code>[ACTIVE_DEV]</code></td></tr>
  </tbody>
</table>

<details>
<summary><b><code>OP-01 // HPE_iLO_NOC_DASHBOARD</code></b> — real-time hardware telemetry &amp; uptime</summary>

<br/>

```text
 ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
 │  HPE  N1    │  │  HPE  N2    │  │  HPE  N3    │  │  HPE  N4    │  │  HPE  N5    │
 │  iLO  ▣     │  │  iLO  ▣     │  │  iLO  ▣     │  │  iLO  ▣     │  │  iLO  ▣     │
 └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
        └────────────────┴────────┬───────┴────────────────┴────────────────┘
                                  │  out-of-band management (iLO REST / Redfish)
                         ┌────────▼────────┐
                         │  poller         │  interval loop · timeout · retry
                         └────────┬────────┘
                                  │  normalized health records
                         ┌────────▼────────┐
                         │  NOC dashboard  │  status matrix · uptime · alerts
                         └─────────────────┘
```

| SIGNAL | SOURCE | WHY IT MATTERS |
|:--|:--|:--|
| `power_state` | iLO | catch unplanned shutdowns before users do |
| `health_rollup` | iLO system health | single-glance green / amber / red per node |
| `thermal` | fans · temperature sensors | early warning for server-room cooling issues |
| `power_supply` | PSU status | redundancy loss on a node is silent without this |
| `storage` | controller / drive state | degraded arrays need action before a second failure |
| `uptime` | poll history | availability record per node |

```yaml
# illustrative dashboard config — credentials live in env, never in the repo
noc:
  poll_interval_s: 30
  timeout_s: 5
  nodes:
    - { id: N1, host: "${ILO_N1_HOST}" }
    - { id: N2, host: "${ILO_N2_HOST}" }
    - { id: N3, host: "${ILO_N3_HOST}" }
    - { id: N4, host: "${ILO_N4_HOST}" }
    - { id: N5, host: "${ILO_N5_HOST}" }
  auth:
    user: "${ILO_USER}"
    pass: "${ILO_PASS}"
  states: [OK, WARNING, CRITICAL, UNREACHABLE]
```

</details>

<details>
<summary><b><code>OP-02 // ESP32-S3_ENVIRONMENTAL_TELEMETRY</code></b> — server-room temperature &amp; humidity node</summary>

<br/>

```text
  ┌──────────────┐   1-wire    ┌───────────────┐    Wi-Fi     ┌──────────────────┐
  │ DHT11/DHT22  │────────────►│   ESP32-S3    │─────────────►│  NOC / dashboard │
  │ temp · RH    │   GPIO      │   sample loop │   JSON push  │  thresholds·alert│
  └──────────────┘             └───────────────┘              └──────────────────┘
```

| SENSOR | RANGE | ACCURACY | NOTE |
|:--|:--|:--|:--|
| `DHT11` | 0–50 °C · 20–80 % RH | ±2 °C · ±5 % RH | cheap, fine for trend lines |
| `DHT22` | −40–80 °C · 0–100 % RH | ±0.5 °C · ±2–5 % RH | preferred for the server room; read no faster than every 2 s |

```json
{
  "node": "env-srvroom-01",
  "mcu": "ESP32-S3",
  "sensor": "DHT22",
  "metrics": { "temp_c": 22.4, "humidity_rh": 41.0 },
  "thresholds": { "temp_warn_c": 27, "temp_crit_c": 32, "rh_min": 20, "rh_max": 60 },
  "state": "NOMINAL"
}
```

</details>

<details>
<summary><b><code>OP-03 // INTRANET_PRINTER_&_SLA_FAULT_TRACKER</code></b> — PHP / MySQL internal ticketing</summary>

<br/>

```text
  OPEN ──► ASSIGNED ──► IN_PROGRESS ──► RESOLVED ──► CLOSED
    │                        │
    │                        └──► WAITING_PARTS / WAITING_VENDOR ──┐
    │                                                              │
    └──────────────── SLA clock runs from OPEN ────────────────────┘ (paused while waiting on vendor)
```

```sql
-- illustrative schema excerpt
CREATE TABLE devices (
  id          INT AUTO_INCREMENT PRIMARY KEY,
  vendor      ENUM('Zebra','Kyocera','Brother') NOT NULL,
  model       VARCHAR(64)  NOT NULL,          -- ZC100, ZD220, GC420t, ECOSYS ...
  location    VARCHAR(128) NOT NULL,
  criticality ENUM('CLINICAL','STANDARD') DEFAULT 'STANDARD'
);

CREATE TABLE tickets (
  id          INT AUTO_INCREMENT PRIMARY KEY,
  device_id   INT NOT NULL,
  fault       VARCHAR(255) NOT NULL,
  state       ENUM('OPEN','ASSIGNED','IN_PROGRESS','WAITING','RESOLVED','CLOSED') DEFAULT 'OPEN',
  opened_at   DATETIME DEFAULT CURRENT_TIMESTAMP,
  resolved_at DATETIME NULL,
  FOREIGN KEY (device_id) REFERENCES devices(id)
);
```

**Why it exists:** label and wristband printers on clinical floors are not "just printers". The tracker gives every fault an owner, a timestamp and an SLA, and builds a per-device failure history that informs replacement decisions.

</details>

<details>
<summary><b><code>OP-04 // HARBI_PARÇA</code></b> — automotive spare-parts startup · Google Play + App Store</summary>

<br/>

<img src="https://img.shields.io/badge/GOOGLE_PLAY-PUBLISHED-00f0ff?style=for-the-badge&logo=googleplay&logoColor=00f0ff&labelColor=0d1117" alt="google play"/>
<img src="https://img.shields.io/badge/APP_STORE-PUBLISHED-00f0ff?style=for-the-badge&logo=appstore&logoColor=00f0ff&labelColor=0d1117" alt="app store"/>
<img src="https://img.shields.io/badge/PAYMENTS-HALKBANK_NESTPAY-ff0055?style=for-the-badge&labelColor=0d1117" alt="nestpay"/>

```text
 [app] checkout
     │
     ▼
 [backend] create order ─► build NestPay request ─► sign hash server-side (store key never ships in the app)
     │
     ▼
 [bank] 3-D Secure challenge (ACS)
     │
     ▼
 [backend] callback ─► verify response hash ─► check mdStatus / ProcReturnCode
     │                                              │
     ├── valid & approved ──► commit order ─────────┘
     └── invalid / declined ──► fail closed, order stays unpaid
```

**Engineering rules:** the signing key lives only on the server, every callback is re-verified before an order changes state, and failed or tampered responses never mark an order paid.

</details>

<details>
<summary><b><code>OP-05 // HARBIQR</code></b> — cloud restaurant QR ordering</summary>

<br/>

```text
 table QR ──► web menu (no app install) ──► cart ──► order
                                                       │
                         ┌─────────────────────────────┤
                         ▼                             ▼
                  kitchen panel                 waiter / cashier panel
                  (incoming queue)              (table state · bill)
```

| MODULE | ROLE |
|:--|:--|
| `menu` | per-venue catalog, categories, availability toggles |
| `table` | QR-bound table identity, session per seating |
| `order` | cart → order pipeline, status updates |
| `panel` | kitchen and service views |
| `tenant` | multi-restaurant isolation in the cloud deployment |

</details>

<details>
<summary><b><code>OP-06 // RQM_CORE</code></b> — modular FiveM roleplay framework</summary>

<br/>

```text
rqm_core/                         # rq_core lineage — shared core, exports, events
├── rqm_lsfmd_fire/               # LSFMD fire & rescue department package
│   ├── suppression/              #   fire behaviour + extinguishing gameplay
│   ├── rescue/                   #   rescue / extrication scenarios
│   ├── vehicles/                 #   apparatus, equipment, loadouts
│   ├── station/                  #   station interiors, duty, staging
│   └── mdt/                      #   mobile data terminal (NUI)
└── rqm_roadcreator/              # in-game road / scene authoring tool
```

```lua
-- fxmanifest.lua  (illustrative layout for a rqm module)
fx_version 'cerulean'
game 'gta5'
lua54 'yes'

name        'rqm_lsfmd_fire'
author      'Lemuradam // Aleron Software'
dependency  'rqm_core'

shared_scripts { 'config.lua', 'shared/*.lua' }
client_scripts { 'client/*.lua' }
server_scripts { 'server/*.lua' }

ui_page 'web/index.html'
files   { 'web/**' }
```

| PLATFORM | RUNTIME | WORK |
|:--|:--|:--|
| `FiveM` | Lua · NUI (HTML/CSS/JS) | `rqm_core` modules, MDT interfaces |
| `RedM` | Lua (CFX) | framework ports, server scripting |
| `Garry's Mod` | GLua | addons, model pipeline via Crowbar |
| `s&box` | C# | experimental gameplay systems |

```text
 3D / ASSET PIPELINE
 Blender ──► export ──┬──► Crowbar ──► Source engine models (Garry's Mod)
                      └──► OpenIV / CodeWalker ──► GTA V assets & map edits (FiveM)
```

</details>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 0x04 // HARDWARE_&_ROBOTICS_LAB

> `// R&D bench — personal desktop companion robot · status: [PROTOTYPING]`

```text
        ┌──────────────┐                                   ┌──────────────┐
        │  microphone  │                                   │   speaker    │
        └──────┬───────┘                                   └──────▲───────┘
               │ audio in                                         │ audio out
     ┌─────────▼──────────────────────────────────────────────────┴─────────┐
     │  RASPBERRY PI 4 // brain                                             │
     │  wake word ─► speech-to-text ─► LOCAL LLM ─► text-to-speech          │
     │                         │                                            │
     │                         └──► intent / emotion state                  │
     └─────────────────────────────────┬────────────────────────────────────┘
                                       │ serial / UART
     ┌─────────────────────────────────▼────────────────────────────────────┐
     │  ESP32-S3 // body                                                    │
     │  OLED face rendering · expression states · sensor I/O                │
     └──────────────────────────────────────────────────────────────────────┘
```

<table>
  <thead><tr><th align="left">COMPONENT</th><th align="left">ROLE</th><th align="left">WHY THIS PART</th></tr></thead>
  <tbody>
    <tr><td><code>Raspberry Pi 4</code></td><td>voice pipeline · local LLM orchestration</td><td>full Linux, enough headroom for audio + inference glue</td></tr>
    <tr><td><code>ESP32-S3</code></td><td>real-time body controller</td><td>dedicated MCU keeps the face responsive while the Pi thinks</td></tr>
    <tr><td><code>OLED display</code></td><td>expressive face</td><td>high contrast, low power, readable at desk distance</td></tr>
    <tr><td><code>Local LLM</code></td><td>conversation engine</td><td>offline-first, private by design, no cloud round-trip</td></tr>
  </tbody>
</table>

```json
{
  "unit": "companion-proto",
  "brain": "raspberry-pi-4",
  "body": "esp32-s3",
  "display": "oled",
  "voice": { "input": "local-stt", "llm": "local", "output": "local-tts" },
  "design_principles": ["offline-first", "private-by-default", "split brain/body"],
  "state": "PROTOTYPING"
}
```

<img src="./assets/divider.svg" width="100%" alt=""/>

## 0x05 // TECHNICAL_ARSENAL

<table>
  <tr>
    <td width="170"><code>NETWORK // INFRA</code></td>
    <td>
      <img src="https://img.shields.io/badge/MIKROTIK-0d1117?style=for-the-badge&logo=mikrotik&logoColor=00f0ff" alt="mikrotik"/>
      <img src="https://img.shields.io/badge/WINBOX-0d1117?style=for-the-badge&logo=mikrotik&logoColor=00f0ff" alt="winbox"/>
      <img src="https://img.shields.io/badge/UBIQUITI_UNIFI-0d1117?style=for-the-badge&logo=ubiquiti&logoColor=00f0ff" alt="unifi"/>
      <img src="https://img.shields.io/badge/HPE_iLO-0d1117?style=for-the-badge&logo=hewlettpackardenterprise&logoColor=00f0ff" alt="hpe ilo"/>
      <img src="https://img.shields.io/badge/SYNOLOGY_DSM-0d1117?style=for-the-badge&logo=synology&logoColor=00f0ff" alt="synology"/>
      <img src="https://img.shields.io/badge/WINDOWS_DEPLOY-0d1117?style=for-the-badge&logo=windows&logoColor=00f0ff" alt="windows"/>
    </td>
  </tr>
  <tr>
    <td><code>SECURITY</code></td>
    <td>
      <img src="https://img.shields.io/badge/WIRESHARK-0d1117?style=for-the-badge&logo=wireshark&logoColor=ff0055" alt="wireshark"/>
      <img src="https://img.shields.io/badge/TRYHACKME-0d1117?style=for-the-badge&logo=tryhackme&logoColor=ff0055" alt="tryhackme"/>
      <img src="https://img.shields.io/badge/IP_SUBNETTING-0d1117?style=for-the-badge&logo=cisco&logoColor=ff0055" alt="subnetting"/>
      <img src="https://img.shields.io/badge/RESPONSIBLE_DISCLOSURE-0d1117?style=for-the-badge&logo=django&logoColor=ff0055" alt="disclosure"/>
    </td>
  </tr>
  <tr>
    <td><code>LANGUAGES</code></td>
    <td>
      <img src="https://img.shields.io/badge/LUA-0d1117?style=for-the-badge&logo=lua&logoColor=00f0ff" alt="lua"/>
      <img src="https://img.shields.io/badge/C%23-0d1117?style=for-the-badge&logo=dotnet&logoColor=00f0ff" alt="csharp"/>
      <img src="https://img.shields.io/badge/PHP-0d1117?style=for-the-badge&logo=php&logoColor=00f0ff" alt="php"/>
      <img src="https://img.shields.io/badge/PYTHON-0d1117?style=for-the-badge&logo=python&logoColor=00f0ff" alt="python"/>
      <img src="https://img.shields.io/badge/JAVASCRIPT-0d1117?style=for-the-badge&logo=javascript&logoColor=00f0ff" alt="javascript"/>
      <img src="https://img.shields.io/badge/NODE.JS-0d1117?style=for-the-badge&logo=nodedotjs&logoColor=00f0ff" alt="nodejs"/>
      <img src="https://img.shields.io/badge/HTML5-0d1117?style=for-the-badge&logo=html5&logoColor=00f0ff" alt="html"/>
      <img src="https://img.shields.io/badge/CSS-0d1117?style=for-the-badge&logo=css&logoColor=00f0ff" alt="css"/>
      <img src="https://img.shields.io/badge/FLUTTER-0d1117?style=for-the-badge&logo=flutter&logoColor=00f0ff" alt="flutter"/>
    </td>
  </tr>
  <tr>
    <td><code>DATA // CLOUD</code></td>
    <td>
      <img src="https://img.shields.io/badge/MYSQL-0d1117?style=for-the-badge&logo=mysql&logoColor=00f0ff" alt="mysql"/>
      <img src="https://img.shields.io/badge/ORACLE-0d1117?style=for-the-badge&logo=oracle&logoColor=00f0ff" alt="oracle"/>
      <img src="https://img.shields.io/badge/SUPABASE-0d1117?style=for-the-badge&logo=supabase&logoColor=00f0ff" alt="supabase"/>
      <img src="https://img.shields.io/badge/HEIDISQL-0d1117?style=for-the-badge&logo=mariadb&logoColor=00f0ff" alt="heidisql"/>
      <img src="https://img.shields.io/badge/PHPMYADMIN-0d1117?style=for-the-badge&logo=phpmyadmin&logoColor=00f0ff" alt="phpmyadmin"/>
      <img src="https://img.shields.io/badge/VERCEL-0d1117?style=for-the-badge&logo=vercel&logoColor=00f0ff" alt="vercel"/>
      <img src="https://img.shields.io/badge/RAILWAY-0d1117?style=for-the-badge&logo=railway&logoColor=00f0ff" alt="railway"/>
      <img src="https://img.shields.io/badge/GIT-0d1117?style=for-the-badge&logo=git&logoColor=00f0ff" alt="git"/>
      <img src="https://img.shields.io/badge/GITHUB-0d1117?style=for-the-badge&logo=github&logoColor=00f0ff" alt="github"/>
    </td>
  </tr>
  <tr>
    <td><code>GAME // 3D</code></td>
    <td>
      <img src="https://img.shields.io/badge/FIVEM-0d1117?style=for-the-badge&logo=fivem&logoColor=ff0055" alt="fivem"/>
      <img src="https://img.shields.io/badge/REDM-0d1117?style=for-the-badge&logo=rockstargames&logoColor=ff0055" alt="redm"/>
      <img src="https://img.shields.io/badge/GARRY'S_MOD-0d1117?style=for-the-badge&logo=steam&logoColor=ff0055" alt="garrys mod"/>
      <img src="https://img.shields.io/badge/S%26BOX-0d1117?style=for-the-badge&logo=steam&logoColor=ff0055" alt="s&box"/>
      <img src="https://img.shields.io/badge/BLENDER-0d1117?style=for-the-badge&logo=blender&logoColor=ff0055" alt="blender"/>
      <img src="https://img.shields.io/badge/CROWBAR-0d1117?style=for-the-badge&logoColor=ff0055" alt="crowbar"/>
      <img src="https://img.shields.io/badge/OPENIV-0d1117?style=for-the-badge&logoColor=ff0055" alt="openiv"/>
      <img src="https://img.shields.io/badge/CODEWALKER-0d1117?style=for-the-badge&logoColor=ff0055" alt="codewalker"/>
      <img src="https://img.shields.io/badge/NUI-0d1117?style=for-the-badge&logo=html5&logoColor=ff0055" alt="nui"/>
    </td>
  </tr>
  <tr>
    <td><code>HARDWARE</code></td>
    <td>
      <img src="https://img.shields.io/badge/ESP32--S3-0d1117?style=for-the-badge&logo=espressif&logoColor=00f0ff" alt="esp32-s3"/>
      <img src="https://img.shields.io/badge/RASPBERRY_PI_4-0d1117?style=for-the-badge&logo=raspberrypi&logoColor=00f0ff" alt="raspberry pi"/>
      <img src="https://img.shields.io/badge/OLED-0d1117?style=for-the-badge&logoColor=00f0ff" alt="oled"/>
      <img src="https://img.shields.io/badge/DHT11%2F22-0d1117?style=for-the-badge&logo=arduino&logoColor=00f0ff" alt="dht"/>
      <img src="https://img.shields.io/badge/LOCAL_LLM-0d1117?style=for-the-badge&logo=ollama&logoColor=00f0ff" alt="local llm"/>
    </td>
  </tr>
  <tr>
    <td><code>TOOLCHAIN</code></td>
    <td>
      <img src="https://img.shields.io/badge/VS_CODE-0d1117?style=for-the-badge&logo=vscodium&logoColor=00f0ff" alt="vs code"/>
      <img src="https://img.shields.io/badge/VISUAL_STUDIO-0d1117?style=for-the-badge&logo=dotnet&logoColor=00f0ff" alt="visual studio"/>
      <img src="https://img.shields.io/badge/VOICEMEETER_BANANA-0d1117?style=for-the-badge&logoColor=00f0ff" alt="voicemeeter"/>
      <img src="https://img.shields.io/badge/CLICKUP-0d1117?style=for-the-badge&logo=clickup&logoColor=00f0ff" alt="clickup"/>
    </td>
  </tr>
  <tr>
    <td><code>ENDPOINT FLEET</code></td>
    <td>
      <img src="https://img.shields.io/badge/ZEBRA_ZC100-0d1117?style=for-the-badge&logoColor=00f0ff" alt="zebra zc100"/>
      <img src="https://img.shields.io/badge/ZEBRA_ZD220-0d1117?style=for-the-badge&logoColor=00f0ff" alt="zebra zd220"/>
      <img src="https://img.shields.io/badge/ZEBRA_GC420t-0d1117?style=for-the-badge&logoColor=00f0ff" alt="zebra gc420t"/>
      <img src="https://img.shields.io/badge/KYOCERA_ECOSYS-0d1117?style=for-the-badge&logoColor=00f0ff" alt="kyocera"/>
      <img src="https://img.shields.io/badge/BROTHER-0d1117?style=for-the-badge&logoColor=00f0ff" alt="brother"/>
    </td>
  </tr>
  <tr>
    <td><code>HEALTHCARE IT</code></td>
    <td>
      <img src="https://img.shields.io/badge/MEDDATA_HBYS-0d1117?style=for-the-badge&logoColor=ff0055" alt="meddata hbys"/>
      <img src="https://img.shields.io/badge/E--NAB%C4%B0Z-0d1117?style=for-the-badge&logoColor=ff0055" alt="e-nabiz"/>
      <img src="https://img.shields.io/badge/ZKR_NURSE_CALL-0d1117?style=for-the-badge&logoColor=ff0055" alt="zkr nurse call"/>
    </td>
  </tr>
</table>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 0x06 // LIVE_TELEMETRY

<!--
  Live cards come from public community instances. If any card shows an error or
  rate-limit message, deploy your own copy (github-readme-stats on Vercel) and swap
  the host in the URLs below — query parameters stay the same.
-->

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=Lemuradam&show_icons=true&include_all_commits=true&count_private=true&rank_icon=github&bg_color=0d1117&title_color=00f0ff&icon_color=ff0055&text_color=c9d1d9&border_color=30363d&custom_title=LEMURADAM%20%2F%2F%20NODE%20STATS" alt="github stats"/>
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Lemuradam&layout=compact&langs_count=8&bg_color=0d1117&title_color=00f0ff&text_color=c9d1d9&border_color=30363d&custom_title=LANG%20%2F%2F%20DISTRIBUTION" alt="top languages"/>

<br/>

<img width="80%" src="https://streak-stats.demolab.com/?user=Lemuradam&background=0D1117&border=30363D&stroke=30363D&ring=FF0055&fire=FF0055&currStreakNum=00F0FF&sideNums=00F0FF&currStreakLabel=00F0FF&sideLabels=8B949E&dates=8B949E" alt="commit streak"/>

<br/>

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Lemuradam&bg_color=0d1117&color=c9d1d9&line=00f0ff&point=ff0055&area=true&area_color=00f0ff&title_color=00f0ff&hide_border=false&border_color=30363d&custom_title=ACTIVITY%20%2F%2F%2030-DAY%20PACKET%20TRACE" alt="activity graph"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

<div align="center">

```text
┌──────────────────────────────────────────────────────────────────────┐
│  [EOF] // channel held open — issues and PRs are the fastest route   │
│  LEMURADAM :: ALERON SOFTWARE :: packets don't lie                   │
└──────────────────────────────────────────────────────────────────────┘
```

<img src="https://komarev.com/ghpvc/?username=Lemuradam&label=PROFILE%20HITS&color=00f0ff&style=for-the-badge&labelColor=0d1117" alt="profile views"/>

</div>
