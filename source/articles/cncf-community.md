# The people and groups behind the projects

**Covers:** CNCF, TOC, Sandbox, Incubating, Graduated, SIG, KEP, SRE, Platform engineering, DevOps

## What problem does this solve? {#overview}
Open source projects are only as healthy as the people and rules around them. Before you depend on a project, or want to help with one, it pays to know who looks after it.

## CNCF {#cncf}
The Cloud Native Computing Foundation is part of the Linux Foundation. It gives projects such as Kubernetes, Prometheus and containerd a neutral home, so that no single company owns them. It also runs events such as KubeCon. Members include vendors, cloud providers and end users, meaning companies that run the software themselves. Anyone can contribute code, documentation, testing or help for other users, and a code of conduct sets how people treat each other.

## TOC {#toc}
The Technical Oversight Committee is CNCF's technical leadership. It decides which projects join and when they move up.

## Sandbox {#sandbox}
CNCF projects have three maturity levels. Sandbox is the entry level, for early ideas that are still experimenting.

## Incubating {#incubating}
An incubating project has real users in production and a growing group of contributors.

## Graduated {#graduated}
A graduated project has shown wide adoption, solid governance and attention to security. Kubernetes and Prometheus are graduated.

## SIG {#sig}
Kubernetes itself is too large for one team, so work is divided among Special Interest Groups. SIG Network looks after networking, SIG Docs after documentation, and so on. Meetings are open, and a newcomer can listen in.

## KEP {#kep}
A significant change begins as a Kubernetes Enhancement Proposal. It explains the problem, the design and the plan, and the owning SIG reviews it. Features then usually pass through alpha and beta before they are stable. Kubernetes publishes about three minor releases a year.

## SRE {#sre}
Site Reliability Engineering applies software skills to operations. An SRE sets service objectives, automates repeated work and learns from incidents without blaming people.

## Platform engineering {#platform-engineering}
A platform team builds an internal developer platform: ready, self-service paths to create, deploy and watch a service, so each team does not solve the same problems again.

## DevOps {#devops}
DevOps is a culture more than a job title. The people who build software and the people who run it share responsibility and tools.

## A worked example {#example}
Your team wants a new log tool. You compare two candidates. The first is in Sandbox, with 3 active maintainers from 1 company. The second is Graduated, with many maintainers from several companies. If the single company behind the first changes its plans, 3 of 3 maintainers may leave. For something in production, the second is the safer choice. For an experiment, the first may be fine.

Later you find a bug in a scheduling feature. You search the project's issues, find which SIG owns it, and report it with the steps to reproduce it. If you want a larger change, you discuss it with the SIG and help write a KEP.

## A common mistake {#mistake}
A common slip is reading the maturity level as a quality score. It tells you about adoption and governance. A Sandbox project can be well written, and a Graduated one can still be wrong for your case. Also check current status on the CNCF site, since projects move.

## Key points {#key-points}
- CNCF is a neutral home inside the Linux Foundation, guided technically by the TOC.
- Projects move from Sandbox to Incubating to Graduated.
- SIGs own areas of Kubernetes, and large changes start as KEPs.
- SRE, platform engineering and DevOps are related ways of working.
