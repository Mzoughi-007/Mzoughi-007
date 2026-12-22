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
    'background': '#0d1117',
    'primaryColor': '#0f1724',
    'primaryTextColor': '#e6edf3',
    'primaryBorderColor': '#58d68d',
    'lineColor': '#58d68d',
    'edgeLabelBackground': '#0d1117',
    'fontFamily': 'ui-monospace, SFMono-Regular, Menlo, monospace'
  }
}}%%
flowchart TB
  T_LBL["`0x01 // Targets`"]:::lblMint
  AND("Android"):::mint
  WIN("Windows"):::mint

  A_LBL["`0x02 // Analysis`"]:::lblOrange
  BEH("Behavior<br/>Structure & runtime"):::orange

  O_LBL["`0x03 // Output`"]:::lblTeal
  TI("Threat Intel<br/>Reports · IoCs · C2"):::teal
  AUT("Automation<br/>Python tooling"):::teal

  T_LBL --- AND
  T_LBL --- WIN

  AND -->|"Static & dynamic"| BEH
  WIN -->|"PE · ASM · Ghidra"| BEH

  BEH --> A_LBL
  A_LBL --> O_LBL

  O_LBL --- TI
  O_LBL --- AUT

  classDef mint fill:#10221d,stroke:#7ef2a6,stroke-width:2px,color:#e6fff2
  classDef orange fill:#241710,stroke:#ff9233,stroke-width:2px,color:#fff1e6
  classDef teal fill:#101a29,stroke:#5eead4,stroke-width:2px,color:#e6fffb

  classDef lblMint fill:none,stroke:none,color:#7ef2a6,font-weight:bold
  classDef lblOrange fill:none,stroke:none,color:#ff9233,font-weight:bold
  classDef lblTeal fill:none,stroke:none,color:#5eead4,font-weight:bold

  linkStyle 0,1,6,7,8 stroke:#30363d,stroke-width:1px,stroke-dasharray:3 3
```

## `0x02` Toolbox

`Ghidra` · `Python` · `Assembly`

## `0x03` Current focus

```text
[>] Hands-on malware analysis projects
[>] Android and Windows reverse engineering
[>] Threat intelligence investigations
```

---

<p align="center">
  <img src="./dragon-greenfire-footer.gif" alt="Two pixel dragon heads open their mouths and breathe fire, revealing: strings ./me | grep curious" width="100%">
</p>
