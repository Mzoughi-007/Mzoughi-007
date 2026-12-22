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
  AND("Android")
  WIN("Windows")
  BEH("Behavior<br/>Structure & runtime")
  TI("Threat Intel<br/>Reports · IoCs · C2")
  AUT("Automation<br/>Python tooling")

  AND -->|"Static &<br/>dynamic"| BEH
  WIN -->|"PE · ASM<br/>Ghidra"| BEH
  BEH -->|"Reports<br/>& IoCs"| TI
  BEH -->|"Scripts &<br/>tooling"| AUT

  style AND fill:#10221d,stroke:#7ef2a6,stroke-width:2px,color:#e6fff2
  style WIN fill:#10221d,stroke:#7ef2a6,stroke-width:2px,color:#e6fff2
  style BEH fill:#241710,stroke:#ff9233,stroke-width:2px,color:#fff1e6
  style TI fill:#101a29,stroke:#5eead4,stroke-width:2px,color:#e6fffb
  style AUT fill:#101a29,stroke:#5eead4,stroke-width:2px,color:#e6fffb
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
