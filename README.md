[![Digital forensics and incident response by Juwon Bang in Tokyo](./assets/dfir-profile.png)](https://juwon1405.github.io/)

I investigate security incidents and design detections in Tokyo. I built
[Agentic-DFIR](https://github.com/Juwon1405/agentic-dfir) and write field notes on packet analysis and Windows forensics.

**[Browse all guides and tools](https://juwon1405.github.io/#resources)** /
[Projects](https://juwon1405.github.io/#systems) /
[Writing](https://juwon1405.github.io/#writing) /
[Background](https://juwon1405.github.io/#proof) /
[Email](mailto:juwon1405.jp@gmail.com)

### Field guides & tools

**What did the second USB check add?**

In a Windows lab, [finding F-013](https://github.com/Juwon1405/agentic-dfir/blob/a17e90b8a3c5ab5431f0da9f354f315082257f99/examples/out/ref-01/report.json#L28-L36) puts an IP KVM connection
about three minutes before sign-in. The agent cites two USB history checks.

<details>
<summary>Compare the two calls</summary>

[Both calls](https://github.com/Juwon1405/agentic-dfir/blob/a17e90b8a3c5ab5431f0da9f354f315082257f99/examples/out/ref-01/audit.jsonl#L2-L3) use `setupapi.dev.log` and the `SYSTEM` registry hive. The second call narrows
the search to March 2026. It adds no new source.

To check who used the KVM, I’d look for a session record on the KVM itself.

[Read the Windows case](https://github.com/Juwon1405/agentic-dfir/blob/main/docs/case-ip-kvm.md) / [Explore Agentic-DFIR](https://github.com/Juwon1405/agentic-dfir)

</details>

**[Six checks before you trust a timeline](https://github.com/Juwon1405/GitNote/blob/main/Resources/field-notes-2026-12.md)**

One connection, two DNS questions, three rows. Try the
[sample CSV](https://github.com/Juwon1405/GitNote/blob/main/Resources/timeline-example.csv)
to see why the second question reaches the log store first.

| Topic | Guides, tools & labs |
| :--- | :--- |
| [Windows](https://juwon1405.github.io/#windows) | [Windows EVTX](https://github.com/Juwon1405/GitNote/blob/main/Resources/%5BCheatsheet%5D%20evtx-threat-hunting-2026.md) / [Hayabusa](https://github.com/Yamato-Security/hayabusa) |
| [macOS & Linux](https://juwon1405.github.io/#unix) | [Unified Log](https://github.com/Juwon1405/GitNote/blob/main/Resources/%5BCheatsheet%5D%20macos-unified-log-triage.md) / [mac_apt](https://github.com/ydkhatri/mac_apt) |
| [Cloud & identity](https://juwon1405.github.io/#identity) | [AWS & Entra ID](https://github.com/Juwon1405/GitNote/blob/main/Resources/%5BCheatsheet%5D%20cloud-dfir-aws-entra.md) / [LogonTracer](https://github.com/JPCERTCC/LogonTracer) |
| [Network & browser](https://juwon1405.github.io/#network) | [Zeek DNS logs](https://docs.zeek.org/en/current/reference/logs/dns.html) / [Browser cache](https://hindsig.ht/blog/hindsight-v2026-11-etags-hashes-and-leveldb-recovery/) |
| [Log pipelines](https://juwon1405.github.io/#telemetry) | [ECS](https://www.elastic.co/docs/reference/ecs/ecs-event) / [OCSF](https://github.com/ocsf/ocsf-schema) / [OpenTelemetry](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/receiver/filelogreceiver/README.md#offset-tracking) |
| [Detection rules](https://juwon1405.github.io/#detection) | [Sigma rules](https://github.com/SigmaHQ/sigma) / [pySigma](https://github.com/SigmaHQ/pySigma) / [Zircolite](https://github.com/wagga40/Zircolite) |
| [Disk & memory](https://juwon1405.github.io/#artifacts) | [dfVFS](https://github.com/log2timeline/dfvfs) / [Plaso](https://github.com/log2timeline/plaso) / [Volatility 3](https://github.com/volatilityfoundation/volatility3) |
| [Timeline analysis](https://juwon1405.github.io/#timelines) | [Memory triage](https://github.com/Juwon1405/GitNote/blob/main/Resources/%5BCheatsheet%5D%20memory-forensics-vol3.md) / [Timesketch](https://github.com/google/timesketch) |
| [Labs & reading](https://juwon1405.github.io/#learning) | [Handbook labs](https://github.com/Juwon1405/claude-code-security-handbook) / [Windows lab](https://github.com/bluecapesecurity/PWF) |

[GitNote collection](https://github.com/Juwon1405/GitNote/tree/main/Resources) /
[12 projects and their releases](https://github.com/Juwon1405/GitNote/blob/main/Resources/awesome-stars.md) /
[Starred repositories](https://github.com/Juwon1405?tab=stars)

### Open-source projects

[![Agentic-DFIR. Read-only tools. Traceable findings.](https://raw.githubusercontent.com/Juwon1405/agentic-dfir/18e8f4d682f82f18f09895a24f5912fd219cfbaa/agentic-dfir-hero.png)](https://github.com/Juwon1405/agentic-dfir)

- **[Agentic-DFIR](https://github.com/Juwon1405/agentic-dfir)** uses [read-only tools](https://github.com/Juwon1405/agentic-dfir#architecture)
  to investigate a case and links findings to the tool calls behind them.

- **[Collector adapter](https://github.com/Juwon1405/agentic-dfir-collector-adapter)** prepares
  Velociraptor offline collections for Agentic-DFIR.

- **[GitNote](https://github.com/Juwon1405/GitNote)** collects my triage guides, detection
  playbooks and research notes.

### Writing & teaching

- [Who was at the keyboard?](https://github.com/Juwon1405/agentic-dfir/blob/main/docs/case-ip-kvm.md)
  How I compared USB history with Windows sign-ins in a lab.

- [The limits of read-only access](https://github.com/Juwon1405/agentic-dfir/blob/main/docs/threat-model.md)
  What a forensic agent can change and what its audit log can prove.

- [Claude Code handbook labs](https://github.com/Juwon1405/claude-code-security-handbook)
  Synthetic logs and exercises for my security analysis handbook in Korean.

- [Network Attack Packet Analysis for Security Practitioners](https://www.yes24.com/Product/Goods/83538369)
  A guide to reading network captures that I co-authored in Korean. Freelec, 2019.

### Background

I started in packet analysis in 2012, worked in infrastructure security and led incident response
in banking. I now lead a DFIR team in Tokyo and serve as principal architect for detection
and response.

<details>
<summary>Book details and recognition</summary>

보안 실무자를 위한 네트워크 공격 패킷 분석

Freelec, November 2019. ISBN 9788965402589.
[Aladin](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=217703927),
[Kyobo](https://product.kyobobook.co.kr/detail/S000001019678),
[Google Books](https://books.google.com/books?id=SIrIywEACAAJ)

- **2018** Patent application for _Security Event Correlation Analysis Apparatus_.

- **2017** Gold Prize at the Korea Open Source Software Developer Contest and fourth place at the
  CCE National Cyber Defense Competition.

- **2015** Special Prize in a bug bounty program.

</details>

<details>
<summary>Research archives and reading lists</summary>

The archives include a
[macOS forensics platform](https://github.com/Juwon1405/yushin-mac-forensics-platform), a
[macOS artifact collector](https://github.com/Juwon1405/yushin-mac-artifact-collector) and a
[GenDFIR replication](https://github.com/Juwon1405/yushin-gendfir-rag).

Reading lists include [DFIR](https://github.com/stars/Juwon1405/lists/dfir),
[Blue Team](https://github.com/stars/Juwon1405/lists/blueteam),
[Tools and Tips](https://github.com/stars/Juwon1405/lists/tools-tips) and
[DevSecOps](https://github.com/stars/Juwon1405/lists/devsecops).

[Notes on Gist](https://gist.github.com/Juwon1405)

</details>

<details>
<summary>Outside security</summary>

[YuShin Trade](https://github.com/Juwon1405/yushin-trade-showcase) and
[YuShin Watch](https://github.com/Juwon1405/yushin-watch-showcase) are two personal projects on
trading policy review and watch market research.

</details>

[Website](https://juwon1405.github.io/) /
[LinkedIn](https://linkedin.com/in/juwon-bang-194b53252) /
[X](https://x.com/Juwon1405_JP) /
[YouTube](https://www.youtube.com/c/DoubleS1405) /
[doubles1405.com](https://doubles1405.com)
