![Ilias P. Misailidis · Enterprise AI and cloud architecture · Build, evaluate, teach](assets/overview.svg)

## Enterprise AI Architecture · Microsoft Foundry · Agentic AIOps

**Senior Microsoft Systems Engineer at Uni Systems**

I design and build secure Enterprise AI and hybrid cloud architectures, transforming traditional infrastructure into intelligent, agent-driven ecosystems.

My work focuses on Microsoft Foundry, Agentic AI & Multi-Agent Systems, RAG, Model Context Protocol (MCP), AI Governance and AIOps, integrating AI capabilities with Microsoft Azure, Hyper-V, SCVMM and enterprise observability platforms.

I believe Enterprise AI must be secure, explainable and accountable. Engineers should understand **what an AI agent observed, what it inferred, what evidence supports its decisions, and who is authorized to approve an action.**

Before Uni Systems, I supported maritime IT operations across seven countries at Angelicoussis Group and led an ICT support team in the Hellenic Navy, developing extensive experience in mission-critical infrastructure and technical leadership.

My current focus is on secure, scalable and governed Enterprise AI architectures, combining intelligent automation with human oversight.

[LinkedIn](https://www.linkedin.com/in/ilias-misailidis/) · [Google Scholar](https://scholar.google.com/citations?user=qPBsXSIAAAAJ) · [Microsoft Learn](https://learn.microsoft.com/en-gb/users/iliaspmisailidis-9652/transcript/7k42kunpkowoqe0) · [Microsoft Tech Community](https://techcommunity.microsoft.com/users/iliasmisailidis/770533) · [Credly](https://www.credly.com/users/ilias-p-misailidis/badges/credly) · [Sessionize Speaker Profile](https://sessionize.com/ilias-p-misailidis/)

## Start with a question

| Lab | What you can try | Automated checks |
| --- | --- | --- |
| [01 · MCP weather tool](https://github.com/IliasMisailidis/MCP-Server) | Can a successful HTTP response break an AI tool? [Trace a request](https://github.com/IliasMisailidis/MCP-Server/blob/main/projects/project-001-weather-agent/docs/student-guide/08-contract-check.md) through FastMCP and FastAPI with a simulated provider. | [![Lab checks](https://github.com/IliasMisailidis/MCP-Server/actions/workflows/portfolio-checks.yml/badge.svg?branch=main)](https://github.com/IliasMisailidis/MCP-Server/actions/workflows/portfolio-checks.yml) |
| [02 · Hybrid AIOps](https://github.com/IliasMisailidis/Cloud-AI-Troubleshoot) | When is an HTTP 503 enough to identify a cause? [Grade two reports](https://github.com/IliasMisailidis/Cloud-AI-Troubleshoot/tree/main/labs/incident-evaluation) against the same incident with different evidence. | [![Lab checks](https://github.com/IliasMisailidis/Cloud-AI-Troubleshoot/actions/workflows/portfolio-checks.yml/badge.svg?branch=main)](https://github.com/IliasMisailidis/Cloud-AI-Troubleshoot/actions/workflows/portfolio-checks.yml) |
| [03 · Architecture Academy](https://github.com/IliasMisailidis/Enterprise-AI-Cloud-Architect-Academy) | Why did a valid number lead to bad advice? [Teach a 25-minute workshop](https://github.com/IliasMisailidis/Enterprise-AI-Cloud-Architect-Academy/tree/main/workshops/contract-review) with a Python exercise and a review key. | [![Lab checks](https://github.com/IliasMisailidis/Enterprise-AI-Cloud-Architect-Academy/actions/workflows/portfolio-checks.yml/badge.svg?branch=main)](https://github.com/IliasMisailidis/Enterprise-AI-Cloud-Architect-Academy/actions/workflows/portfolio-checks.yml) |
| [04 · Secure Enterprise RAG](https://github.com/IliasMisailidis/Foundry-Secure-Enterprise-RAG) | Can a valid citation become stale? [Run the local lab](https://github.com/IliasMisailidis/Foundry-Secure-Enterprise-RAG/blob/main/docs/student-guide.md) to reject superseded retrieval and generation, unauthorized evidence, and invalid citations. Phase 04 adds a trusted SHA-256 manifest, grant revocation and synthetic tenant isolation. The 68-test suite covers local MCP STDIO and mocked Azure AI Search and Foundry agent adapters; live cloud integration remains pending. | [![Lab checks](https://github.com/IliasMisailidis/Foundry-Secure-Enterprise-RAG/actions/workflows/portfolio-checks.yml/badge.svg?branch=main)](https://github.com/IliasMisailidis/Foundry-Secure-Enterprise-RAG/actions/workflows/portfolio-checks.yml) |

### Microsoft Foundry · What the tests prove

The incident lab checks whether a report cites the right events and withholds a diagnosis when the trace is missing. Its [optional Foundry runner](https://github.com/IliasMisailidis/Cloud-AI-Troubleshoot/blob/main/labs/incident-evaluation/FOUNDRY.md) uses Microsoft Entra authentication. The automated checks use a simulated HTTP transport. Live model accuracy remains unmeasured.

## Enterprise AI Architecture · LinkedIn series

Six design questions guide my writing on [LinkedIn](https://www.linkedin.com/in/ilias-misailidis/).

| Part | Topic | Design question |
| --- | --- | --- |
| 01 | [Designing Production-Ready Enterprise AI Architecture](https://www.linkedin.com/posts/ilias-misailidis_microsoft-azure-enterpriseai-share-7533423826634895360-H9Ts/) | What evidence should an engineer see before approving an AI recommendation? |
| 02 | [Enterprise AI Gateway Architecture](https://www.linkedin.com/posts/ilias-misailidis_microsoft-azure-microsoftfoundry-share-7534511442822127617-cPxY/) | Can an audit identify the specific agent that requested a tool call? |
| 03 | [Secure MCP Architecture](https://www.linkedin.com/posts/ilias-misailidis_microsoft-azure-microsoftfoundry-share-7536378566087925760-2Q6Y/) | How should a client handle untrusted instructions in a tool response? |
| 04 | [Enterprise RAG Architecture](https://www.linkedin.com/posts/ilias-misailidis_enterpriseai-aiarchitecture-rag-share-7538213071417303040-xUBO/) | How do we check access before retrieval and record why a source was shown? |
| 05 | [Multi-Agent Orchestration Architecture](https://www.linkedin.com/posts/ilias-misailidis_enterpriseai-aiarchitecture-multiagentsystems-share-7543311973254520832-ndrQ/) | When one agent delegates to another, whose permissions apply? |
| 06 | [A Valid Citation Can Still Be Wrong](https://www.linkedin.com/posts/ilias-misailidis_microsoftfoundry-agenticai-rag-share-7545034910982492160-FHQ-) | How do we keep asynchronously retrieved evidence aligned with the active conversation-state revision? |

## Community Contributions & Impact

Member of [Microsoft Tech Community](https://techcommunity.microsoft.com/users/iliasmisailidis/770533) since 25 August 2020.

**LinkedIn series · December 2026 – January 2027**  
Combined snapshot: five December post exports received 1 January 2027 and the sixth post export received 2 January 2027. Counts are cumulative at each export, not a simultaneous refresh.

| Published posts | Impressions | Members reached* | Social engagements | Reactions | Comments | Reposts | Saves | Social engagement rate |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 6 | 823 | 437 | 24 | 16 | 7 | 0 | 1 | 2.92% |

\* Members reached is summed across posts and may include the same people more than once. Social engagement rate is calculated as total social engagements divided by total impressions.

Community discussions have explored per-agent identity and audit attribution, read-only MCP tools with human approval gates, indirect prompt injection, and access control and auditability in enterprise RAG.

### Recent Microsoft Foundry community contributions

- **1 Jan 2027 · Microsoft Q&A** — [Enterprise RAG: stale context and citation drift](https://learn.microsoft.com/en-au/answers/questions/6108941/handling-stale-context-and-citation-drift-in-multi): proposed a revision-aware validation gate and an asynchronous retrieval regression test.
- **2 Jan 2027 · Microsoft Q&A** — [DNS delay in VNet-injected hosted agents](https://learn.microsoft.com/en-us/answers/questions/6043903/networking-dns-delay-in-vnet-injected-hosted-agent): proposed a diagnostic-agent DNS propagation probe, separate UDP/TCP and private endpoint checks, and a bounded readiness gate. These are troubleshooting recommendations, not reported live test results.

- **2 Jan 2027 · Microsoft Foundry Blog** — Comment on [Hosted agent network egress controls in Foundry, step by step](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/hosted-agent-network-egress-controls-in-foundry-step-by-step/4583398): proposed a controlled HTTP redirect regression test to check whether the egress policy evaluates each destination independently, with policy decisions correlated against destination-side logs. The test was proposed, not reported as executed.

- **2 Jan 2027 · Microsoft Foundry Blog** — Comment on [How Microsoft Foundry observes, evaluates and improves your agents, wherever they run](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/how-microsoft-foundry-observes-evaluates-and-improves-your-agents-wherever-they-/4581511): proposed tracking evidence freshness, authorization decisions and revision-aware regression checks alongside model evaluation, and shared [LAB-004](https://github.com/IliasMisailidis/Foundry-Secure-Enterprise-RAG), a synthetic-data prototype with 10 passing local tests. Live Foundry integration remains planned.

- **2 Jan 2027 · Microsoft Foundry Discussions** — [PALO Tri-Graph: evidence, context and authority](https://techcommunity.microsoft.com/discussions/azure-ai-foundry-discussions/palo-tri-graph-for-microsoft-foundry-agents--a-study-in-evidence-context-and-aut/4583741): proposed binding approvals to operation identifiers, resource versions and approved parameter digests, with idempotent execution where supported and read-only reconciliation before retrying uncertain writes. These are architecture recommendations, not reported production test results.

## Multi-vendor engineering & architecture

Microsoft Foundry is my current AI specialization; enterprise solutions also require interoperable networking, Linux infrastructure, open protocols, data platforms and operational tooling. My engineering and lab work brings these technology domains together.

| Domain | Technologies and focus |
| --- | --- |
| Networking & security | Cisco networking, IP routing and switching, VLANs, ACLs, network segmentation, security operations and hybrid connectivity |
| Hybrid infrastructure | Windows Server, Linux, Hyper-V, SCVMM, Active Directory and DNS |
| AI integration | Microsoft Foundry, RAG, MCP, local LLM experimentation, Python, FastAPI and structured tool contracts |
| Automation & IaC | Python, PowerShell, GitHub Actions; Terraform as an architecture and infrastructure-as-code focus |
| Observability & AIOps | Prometheus, Grafana, Alertmanager, Loki, PRTG and evidence-based incident diagnosis |
| Data platforms | PostgreSQL, Azure AI Search and access-aware enterprise retrieval |

I distinguish working local labs from proposed integrations or unverified production results. Cloud portability and interoperability are architectural goals, not claims of AWS or Google Cloud certification.

## Microsoft certifications · Expert & Associate

[Verified Microsoft Learn transcript](https://learn.microsoft.com/en-gb/users/iliaspmisailidis-9652/transcript/7k42kunpkowoqe0) · 6 active role-based certifications (1 Expert, 5 Associate).

**Microsoft Learn transcript snapshot · 2 Jan 2027:** 9 active certifications in total (including fundamentals), 12 exams passed, 1 Applied Skills credential, 160 modules, 24 learning paths and 118 hours 34 minutes of completed training.

### Expert

[![Microsoft Certified: Azure Solutions Architect Expert](assets/AZ-305.svg)](https://learn.microsoft.com/en-gb/users/iliaspmisailidis-9652/transcript/7k42kunpkowoqe0)

### Associate

[![Microsoft Certified: Azure AI Apps and Agents Developer Associate](assets/AI-103.svg)](https://learn.microsoft.com/en-gb/users/iliaspmisailidis-9652/transcript/7k42kunpkowoqe0) [![Microsoft Certified: Azure Network Engineer Associate](assets/AZ-700.svg)](https://learn.microsoft.com/en-gb/users/iliaspmisailidis-9652/transcript/7k42kunpkowoqe0) [![Microsoft Certified: Azure Administrator Associate](assets/AZ-104.svg)](https://learn.microsoft.com/en-gb/users/iliaspmisailidis-9652/transcript/7k42kunpkowoqe0) [![Microsoft Certified: Windows Server Administrator Associate](assets/AZ-800-801.svg)](https://learn.microsoft.com/en-gb/users/iliaspmisailidis-9652/transcript/7k42kunpkowoqe0) [![Microsoft 365 Certified: Endpoint Administrator Associate](assets/MD-102.svg)](https://learn.microsoft.com/en-gb/users/iliaspmisailidis-9652/transcript/7k42kunpkowoqe0)

### Microsoft Applied Skills

| Achievement | Earned |
| --- | --- |
| [Generate reports with AI research agents](https://learn.microsoft.com/en-gb/users/iliaspmisailidis-9652/transcript/7k42kunpkowoqe0) | 2 Jan 2027 |

### Microsoft AI badges

| Achievement | Issued by Microsoft |
| --- | --- |
| [Activate Organizational Intelligence with Microsoft IQ - Proficient](https://www.credly.com/badges/9b2ab362-125b-4c89-8071-b47836c5d2be) | 23 Dec 2026 |
| [Agentic AI Hackathon - Proficient](https://www.credly.com/badges/e95d61f2-0c25-47d3-a4e9-ae87dc6f608b) | 5 Nov 2026 |

## Cisco certifications · Specialist & Associate

[Credential profile on Credly](https://www.credly.com/users/ilias-p-misailidis/badges/credly) · Previously earned credentials; current validity is not yet verified.

### Specialist

[![Cisco ENCOR (350-401): Enterprise Core](assets/ENCOR.svg)](https://www.credly.com/users/ilias-p-misailidis/badges/credly)

ENCOR (350-401) reported earned; credential evidence and current validity pending verification. This is not a claim of full CCNP Enterprise certification.

### Associate

[![Cisco Certified Network Associate (CCNA)](assets/CCNA.svg)](https://www.credly.com/users/ilias-p-misailidis/badges/credly) [![Cisco CyberOps Associate](assets/CyberOps.svg)](https://www.credly.com/users/ilias-p-misailidis/badges/credly)

Cisco credentials complement my Microsoft Azure networking and enterprise AI architecture focus. Exact CyberOps badge title pending verification.

## Project Management Institute (PMI)

[![Certified Associate in Project Management (CAPM)](assets/CAPM.svg)](https://www.credly.com/users/ilias-p-misailidis/badges/credly)

Certified Associate in Project Management (CAPM) — earned May 2025; current status pending verification.

## Teaching and research

<img src="assets/portrait.png" alt="Ilias P. Misailidis" width="104" align="right">

Since 2019, I’ve taught more than 1,000 hours in higher and post-secondary education, including postgraduate programming labs at the University of West Attica. I wrote *Wave Propagation in the Earth’s Environment* for the Hellenic Navy Petty Officers’ Academy and developed three Mu.SA course modules on service level management, user support and change support.

I first joined the Microsoft Certified Trainer program in 2020.

I hold an MSc in Internetworked Electronic Systems and am pursuing an MSc in Data Science and Machine Learning at the Hellenic Open University.

## Selected publications

I presented both papers at the Panhellenic Conference on Informatics (PCI).

- **PCI 2020** · [A Review on Propagation Related Issues for mm-Wave and THz Next Generation Cellular Networks](https://doi.org/10.1145/3437120.3437264)
- **PCI 2018** · Visualization of educational data mined from the Moodle e-learning platform

[Research profile and citations on Google Scholar](https://scholar.google.com/citations?user=qPBsXSIAAAAJ)

## Share a result

If you find a counterexample, open an issue in the relevant lab with the input, expected result and observed behavior. Please use synthetic examples and keep private infrastructure details out of public reports.
