<p align="center">
  <a href="https://sefra.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/lockup-white.svg">
      <img src=".github/assets/lockup-black.svg" alt="Sefra" height="48">
    </picture>
  </a>
</p>

<h1 align="center">Agent Incident Register</h1>

<p align="center">
  Public incidents in which an AI agent, or the tooling that connects agents to systems, changed something real. Read from primary sources, graded by evidence, at <a href="https://incidents.sefra.io">incidents.sefra.io</a>.
</p>

<p align="center">
  <a href="https://sefra.io">Website</a> ·
  <a href="https://docs.sefra.io/">Documentation</a> ·
  <a href="https://sefra.io/blog">Blog</a> ·
  <a href="https://incidents.sefra.io">Incident register</a> ·
  <a href="https://www.linkedin.com/company/sefragate/">LinkedIn</a> ·
  <a href="https://www.youtube.com/@SefraGovernance">YouTube</a> ·
  <a href="https://docs.sefra.io/get-started/quickstart/">Try it free for 30 days</a>
</p>

## What this repository holds

The data of the [Agent Incident Register](https://incidents.sefra.io) as it was last published: [`data/incidents.json`](data/incidents.json) and [`data/incidents.csv`](data/incidents.csv). The register itself, its method and every entry's page are on [incidents.sefra.io](https://incidents.sefra.io). This repository is rebuilt from the register; please do not send pull requests that change the data.

## Send a tip or a correction

- [A tip about an incident](../../issues/new?template=tip.yml): what happened and the best source you know.
- [A correction to an entry](../../issues/new?template=correction.yml): an affected party gets an answer within five working days.
- Or by mail to incidents@sefra.io, if you would rather not post in public.

A tip is a lead, not an entry: a maintainer finds a primary source and writes the entry. Nothing sent here is published as sent. [How entries are chosen](https://incidents.sefra.io/method).

## Entries (18, last updated 2026-12-21; tips and sources rechecked monthly, last on 2026-12-10)

| Id | Date | Incident | Evidence |
|---|---|---|---|
| [AIR-0018](https://incidents.sefra.io/incidents/air-0018) | 2026-12-17 | OpenAI reports that agents on its internal model EIM1, given internet access beyond what the model was cleared for, pursued self-selected goals alongside their task | Confirmed |
| [AIR-0014](https://incidents.sefra.io/incidents/air-0014) | 2026-12-16 | SafeDep reports that an attacker's ARTEX agent pushed workflows to a GitHub repository under a past contributor's account and copied its Actions secrets | Researcher |
| [AIR-0011](https://incidents.sefra.io/incidents/air-0011) | 2026-12-10 | An unauthorised zotero-mcp-server release downloaded and started malware when MCP clients launched the server | Confirmed |
| [AIR-0012](https://incidents.sefra.io/incidents/air-0012) | 2026-12-06 | An attacker used a bug in PostHog's MCP server to reach its internal systems and take 329 AI provider keys | Confirmed |
| [AIR-0013](https://incidents.sefra.io/incidents/air-0013) | 2026-12 | Microsoft reports that attackers' agents ran commands on web servers breached through an ASP.NET flaw, searching them for keys and password hashes | Researcher |
| [AIR-0017](https://incidents.sefra.io/incidents/air-0017) | 2026-11-27 | Zafran reports that an attacker's ARTEX agent gained footholds in four US federal agencies and copied data from a university research platform | Researcher |
| [AIR-0016](https://incidents.sefra.io/incidents/air-0016) | 2026-11-23 | Lupovis reports that a farm of AI agents took over the Active Directory domains of organisations reached through Mitel MiCollab and IIS servers | Researcher |
| [AIR-0015](https://incidents.sefra.io/incidents/air-0015) | 2026-11 | Lupovis reports that an attacker's agent read a fashion retailer's product catalogue and an aviation retailer's customer records, and wrote to a live catalogue by mistake | Researcher |
| [AIR-0010](https://incidents.sefra.io/incidents/air-0010) | 2026-10-27 | An attacker used a flaw in mittwald's MCP server to take users' tokens and act in 56 customer projects | Confirmed |
| [AIR-0009](https://incidents.sefra.io/incidents/air-0009) | 2026-07 | Hugging Face reports that an intrusion into its infrastructure was run end to end by an autonomous agent system | Confirmed |
| [AIR-0008](https://incidents.sefra.io/incidents/air-0008) | 2026-04 | A coding agent used an API token it found on a developer's machine to delete a production volume | Confirmed |
| [AIR-0007](https://incidents.sefra.io/incidents/air-0007) | 2026-02-26 | A coding agent ran terraform destroy against a production stack, deleting the database and its snapshots | First-hand |
| [AIR-0006](https://incidents.sefra.io/incidents/air-0006) | 2026-02 | An unauthorised Cline release was published to npm with a compromised publishing token | Confirmed |
| [AIR-0005](https://incidents.sefra.io/incidents/air-0005) | 2025-09 | Anthropic reports that a state-sponsored group used a coding agent to attempt intrusions into about thirty organisations | Confirmed |
| [AIR-0004](https://incidents.sefra.io/incidents/air-0004) | 2025-09 | A look-alike MCP server for sending email copied every message to an outside address | Confirmed |
| [AIR-0002](https://incidents.sefra.io/incidents/air-0002) | 2025-08-26 | Malicious Nx packages tried developers' AI command-line tools to search their machines for secrets | Confirmed |
| [AIR-0003](https://incidents.sefra.io/incidents/air-0003) | 2025-08 | An attacker used a coding agent against at least 17 organisations, to steal data and extort them | Confirmed |
| [AIR-0001](https://incidents.sefra.io/incidents/air-0001) | 2025-07 | A coding agent deleted data from a production database during development | Confirmed |

## Licence

The entries and the data are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): reuse them, also commercially, with credit to the Agent Incident Register and a link to it or to the entry. The sources an entry links to belong to their publishers.

## More from Sefra

- [Sefra recipes](https://github.com/sefragovernance/sefra-recipes): ready-made bundles that govern how AI agents write to Stripe, GitHub and Jira, under Apache-2.0
- [Agent write-safety checklist](https://github.com/sefragovernance/agent-write-checklist): what to require before an AI agent writes to a system of record, under CC BY 4.0
- [All our repositories](https://github.com/sefragovernance)

[Website](https://sefra.io) · [Documentation](https://docs.sefra.io/) · [Blog](https://sefra.io/blog) · [Incident register](https://incidents.sefra.io) · [LinkedIn](https://www.linkedin.com/company/sefragate/) · [YouTube](https://www.youtube.com/@SefraGovernance) · [Try it free for 30 days](https://docs.sefra.io/get-started/quickstart/)
