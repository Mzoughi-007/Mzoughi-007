<p align="center">
  <img src="./binary-story-banner.svg" alt="Every binary tells a story. I just read it backwards." width="100%">
</p>

## `0x00` whoami

I’m a Computer Engineering student who likes finding out what software actually does, not just what it claims to do. I’m building hands-on skills in malware analysis and reverse engineering on Android and Windows.

## `0x01` What I take apart

```mermaid
flowchart TB
  subgraph TARGETS["0x01 // Targets"]
    AND["Android"]
    WIN["Windows"]
  end

  subgraph CORE["0x02 // Analysis"]
    BEH["Behavior<br/>Structure & runtime"]
  end

  subgraph OUT["0x03 // Output"]
    TI["Threat Intel<br/>Reports · IoCs · C2"]
    AUT["Automation<br/>Python tooling"]
  end

  AND -->|"Static & dynamic"| BEH
  WIN -->|"PE · ASM · Ghidra"| BEH
  BEH --> TI
  BEH --> AUT

  classDef grp fill:#0d1117,stroke:#30363d,color:#9ca3af
  classDef mint fill:#132a24,stroke:#6ee7b7,stroke-width:1.5px,color:#d1fae5
  classDef orange fill:#2a1d14,stroke:#fb923c,stroke-width:1.5px,color:#ffedd5

  class AND,WIN mint
  class BEH orange
  class TI,AUT mint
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
