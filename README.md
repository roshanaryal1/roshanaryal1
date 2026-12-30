<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Roshan Aryal, applied AI engineer, Auckland" src="assets/banner-light.svg" width="100%">
</picture>

**Applied AI engineer in Auckland.** I build LLM products end to end: data
pipeline, API, interface, evaluation, tests and deployment.

- Built HireIQ, an AI candidate-assessment platform used by a recruitment team (Apprento)
- Python, TypeScript, FastAPI, React, PostgreSQL, RAG, LLM evaluation
- Bachelor of Information Technology, completed December 2026
- **Available now** for AI engineering, software engineering and automation roles

[Resume](https://roshanaryal.com/resume)

[![Email](https://img.shields.io/badge/Email-roshanaryaal%40gmail.com-087F78?style=flat-square&logo=gmail&logoColor=white)](mailto:roshanaryaal@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-roshanaryaal-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/roshanaryaal/)
[![Website](https://img.shields.io/badge/Web-roshanaryal.com-192430?style=flat-square&logo=googlechrome&logoColor=white)](https://www.roshanaryal.com)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--4758--4977-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0001-4758-4977)

## Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://rentmate.roshanaryal.com"><img src="assets/rentmate.png" alt="RentMate home page"></a>
      <h3>RentMate</h3>
      <p>Peer-to-peer equipment rental marketplace, built solo and live in production. In-browser semantic search on ONNX embeddings with a TF-IDF fallback, a RAG assistant, and a 50-query retrieval evaluation wired into CI as a deploy gate (96% pass).</p>
      <p><b>React · Firebase · Vercel · Stripe (test mode)</b><br><a href="https://rentmate.roshanaryal.com">Live site</a> · code private</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/roshanaryal1/credit-desk"><img src="assets/credit-desk.png" alt="Credit Desk review queue"></a>
      <h3>Credit Desk</h3>
      <p>Credit operations desk for invoice finance. Deterministic checks flag risky invoices, an LLM explains each flag and must cite the source records, a validator rejects anything it cannot ground, and an analyst makes every decision. Includes a trust panel and exact decision replay.</p>
      <p><b>TypeScript · Next.js · PostgreSQL (Drizzle) · LLM on Groq</b><br><a href="https://creditdesk.roshanaryal.com">Live demo</a> · <a href="https://github.com/roshanaryal1/credit-desk">code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/roshanaryal1/SafeRoute"><img src="assets/saferoute.png" alt="SafeRoute inputs and SHAP explanation"></a>
      <h3>SafeRoute</h3>
      <p>Explainable road-risk scoring that shows which conditions raised or lowered every score. <b>First place, Innovation Challenge 2026</b>; presented at the SSD 2026 project showcase. Random Forest with TreeSHAP, R² 0.88 on held-out synthetic data, 32 automated tests.</p>
      <p><b>Python · scikit-learn · SHAP · Streamlit</b><br><a href="https://roadaccident-roshanar-aryal.streamlit.app/">Live demo</a> · <a href="https://github.com/roshanaryal1/SafeRoute">code</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/roshanaryal1/serialisation-ceiling-browser-semantic-retrieval"><img src="assets/serialisation-ceiling.png" alt="Cold-start decomposition chart"></a>
      <h3>Why browser search breaks between 61,000 and 67,000 documents</h3>
      <p>Found and fixed a hard failure in in-browser semantic search: the JSON vector file exceeds Chrome's maximum string length. A binary format is 5.19× smaller and cannot hit the limit. <b>Paper published in the SSD 2026 proceedings.</b> CI re-runs the analysis and checks the published numbers on every push.</p>
      <p><b>JavaScript · WebAssembly · Playwright · Python</b><br><a href="https://github.com/roshanaryal1/serialisation-ceiling-browser-semantic-retrieval">code and data</a></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://switchboard.roshanaryal.com"><img src="assets/switchboard.png" alt="Switchboard showing four planned changes that wait for approval"></a>
      <h3>Switchboard</h3>
      <p>Prototype AI work router. One plain-English request becomes a checked plan across four systems. It looks things up first, asks a person once before any change, then does the work through a policy gateway with retries, undo and a hash-chained audit log. The systems are mocks with fictional data, and the live demo replays recorded plans.</p>
      <p><b>Python · FastAPI · MCP · PostgreSQL · React · TypeScript</b><br><a href="https://switchboard.roshanaryal.com">Live site</a> (login on request) · code private</p>
    </td>
  </tr>
</table>

Also: [home-lab](https://github.com/roshanaryal1/home-lab), an open-source
control plane for local LLM agents with approvals, leases and recovery drills
(Python, SQLite).

## Experience

**AI Engineer (independent contractor), Apprento, Auckland** · April to August 2026

- Built and deployed HireIQ, an AI candidate-intelligence platform, end to end
  into a live recruiter workflow: LLM orchestration, authentication and access
  control, PostgreSQL data layer.
- Structured LLM scoring engine with Pydantic v2 schema validation, corrective
  retry on malformed output and multi-provider failover, plus an offline
  evaluation gate in CI so a prompt or model change that lowers quality fails
  the build.
- Audit logging with SHA-256-hashed personal data; deployed on Railway and
  Vercel with GitHub Actions CI/CD.
- Stack: Python, FastAPI, SQLAlchemy, PostgreSQL with pgvector, Anthropic
  Claude, React 19, Vite, Sentry, OpenTelemetry.

**Software Engineer, industry placement, India New Zealand Business Council** · July to December 2026

- AI operating system built by a three-person team under a formal MOU
  ([repo](https://github.com/India-New-Zealand-Business-Council/inzbc)). My
  scope: the SIP run lifecycle and APIs, a transactional append-only audit
  trail, the FTA Explainer, the Communications Assistant and a cross-repository
  news engine.

## Skills

- **AI and LLM:** Claude and OpenAI APIs, AI agents and tool calling, structured outputs, RAG, pgvector, LLM evaluation
- **Languages:** Python, TypeScript, JavaScript, SQL, Java
- **Backend and data:** FastAPI, Node.js, Spring Boot, PostgreSQL, SQLite, Firestore
- **Frontend:** React, Next.js, Vite, Tailwind CSS
- **Delivery and quality:** GitHub Actions, Docker, Vercel, Railway, pytest, Vitest, Playwright, Sentry, OpenTelemetry

## Publications

- [Large Language Models as Systems Architects](https://doi.org/10.7759/s44389-026-00392-5), Cureus Journal of Computer Science, 2026 ([code](https://github.com/roshanaryal1/llms-as-systems-architects))
- [A Serialisation Ceiling in Browser-Native Semantic Retrieval](https://doi.org/10.2991/978-94-6239-899-3_3), SSD 2026 proceedings, Atlantis Press ([code and data](https://github.com/roshanaryal1/serialisation-ceiling-browser-semantic-retrieval))
- [Model, Not Mode](https://doi.org/10.20944/preprints202610.2826.v1), preprint, under review ([code](https://github.com/roshanaryal1/reasoning-mode-grid))

## Education

**Bachelor of Information Technology**, Otago Polytechnic, Auckland
International Campus, completed December 2026
