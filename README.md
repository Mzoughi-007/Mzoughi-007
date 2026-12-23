<p align="center">
  <img src="./binary-story-banner.svg" alt="Every binary tells a story. I just read it backwards." width="100%">
</p>

## `0x00` whoami

I’m a Computer Engineering student who likes finding out what software actually does, not just what it claims to do. I’m building hands-on skills in malware analysis and reverse engineering on Android and Windows.

## `0x01` What I take apart

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'background': '#0f052d',
    'primaryColor': '#0f052d',
    'primaryTextColor': '#ffffff',
    'primaryBorderColor': '#60f973',
    'lineColor': '#60f973',
    'edgeLabelBackground': '#0f052d',
    'fontFamily': 'ui-monospace, SFMono-Regular, Menlo, monospace'
  }
}}%%
flowchart LR
  AND("Android")
  WIN("Windows")
  BEH("Behavior<br/>Structure & runtime")
  TI("Threat Intel<br/>Reports · IoCs · C2")
  AUT("Automation<br/>Python tooling")

  AND -->|"Static &<br/>dynamic"| BEH
  WIN -->|"PE · ASM<br/>Ghidra"| BEH
  BEH -->|"Reports<br/>& IoCs"| TI
  BEH -->|"Scripts &<br/>tooling"| AUT

  style AND fill:#0f052d,stroke:#60f973,stroke-width:2px,color:#ffffff
  style WIN fill:#0f052d,stroke:#60f973,stroke-width:2px,color:#ffffff
  style BEH fill:#0f052d,stroke:#60f973,stroke-width:2px,color:#ffffff
  style TI fill:#0f052d,stroke:#60f973,stroke-width:2px,color:#ffffff
  style AUT fill:#0f052d,stroke:#60f973,stroke-width:2px,color:#ffffff
```
```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'background': '#0f052d',
    'primaryColor': '#0f052d',
    'primaryTextColor': '#ffffff',
    'primaryBorderColor': '#60f973',
    'lineColor': '#60f973',
    'fontFamily': 'ui-monospace, SFMono-Regular, Menlo, monospace'
  }
}}%%
flowchart LR
  AND("Android<br/><sub>Static & dynamic</sub>")
  WIN("Windows<br/><sub>PE · ASM · Ghidra</sub>")
  BEH("Behavior<br/><sub>Structure & runtime</sub>")
  TI("Threat Intel<br/><sub>Reports · IoCs · C2</sub>")
  AUT("Automation<br/><sub>Python tooling</sub>")

  AND --> BEH
  WIN --> BEH
  BEH --> TI
  BEH --> AUT

  style AND fill:#0f052d,stroke:#60f973,stroke-width:2px,color:#ffffff
  style WIN fill:#0f052d,stroke:#60f973,stroke-width:2px,color:#ffffff
  style BEH fill:#0f052d,stroke:#60f973,stroke-width:2px,color:#ffffff
  style TI fill:#0f052d,stroke:#60f973,stroke-width:2px,color:#ffffff
  style AUT fill:#0f052d,stroke:#60f973,stroke-width:2px,color:#ffffff
```


## `0x02` Toolbox

`Ghidra` · `Python` · `Assembly`

## `0x03` Current focus


| `STATUS` | **OPEN TO PFE INTERNSHIP** — Malware Analysis · Reverse Engineering · Threat Intelligence |
| :--- | :--- |
| `STACK` | Deepening OS internals, memory mappings & deobfuscation via + CTI investigations |
| `PING` | [LinkedIn](https://www.linkedin.com/in/chiraz-m-b7a921274/) |

---

<p align="center">
  <img src="./dragon-greenfire-footer.gif" alt="Two pixel dragon heads open their mouths and breathe fire, revealing: strings ./me | grep curious" width="100%">
</p>
