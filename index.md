---
layout: default
---

<section class="portfolio-section aro-showcase" id="aro" aria-labelledby="aro-title">
  <div class="section-heading">
    <p class="section-kicker"><span class="aro-kicker-mark" aria-hidden="true">A</span> Featured ecosystem</p>
    <h2 id="aro-title">Governed agent workflows, assembled as reusable pieces</h2>
    <p>A modular GitHub Copilot ecosystem for VS Code that separates reusable capabilities from the runtime that coordinates and reviews them.</p>
  </div>

  <article class="project-card project-card-featured aro-card">
    <div class="project-card__copy aro-card__copy">
      <div class="project-card__top">
        <span class="project-card__label"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M12 3 4.5 7v5c0 4.7 3.1 7.7 7.5 9 4.4-1.3 7.5-4.3 7.5-9V7z"/><path d="m8.5 12 2.2 2.2 4.8-5"/></svg>Agent ecosystem</span>
        <span class="project-card__status">VS Code · GitHub Copilot</span>
      </div>
      <div class="aro-card__brand">
        <span>UtopikPrompt</span>
        <h3>Aro</h3>
      </div>
      <p><strong>Problem.</strong> AI-assisted software work often lacks consistent routing, reusable capabilities, and explicit review boundaries. <strong>Architecture.</strong> Aro separates an independently installable agent and skill marketplace from management, model routing, diagnostics, and Preflight and Quality review gates. <strong>My implementation.</strong> I assembled the ecosystem as public VS Code and Copilot repositories, including the Agent Monitor and Evolution roadmap.</p>
      <ul class="project-proof">
        <li><strong>Personal implementation:</strong> specialist coordination, reusable agent and skill packaging, routing, and review-gate boundaries</li>
        <li><strong>Architecture evidence:</strong> Marketplace, Management, Agents, Skills, and Agent Monitor are maintained as separate repositories</li>
        <li><strong>Project status:</strong> public source ecosystem; source links and roadmap are provided below</li>
      </ul>
      <div class="project-card__tags">
        <span>Agent Plugins</span><span>Model routing</span><span>Review gates</span><span>VS Code</span>
      </div>
      <div class="project-card__actions">
        <a class="project-card__cta project-card__cta--primary" href="https://github.com/UtopikPrompt/aro-marketplace">Explore the marketplace <span aria-hidden="true">↗</span></a>
        <a class="project-card__cta project-card__cta--secondary" href="https://github.com/UtopikPrompt/aro-mgmt-for-copilot">Open Management <span aria-hidden="true">→</span></a>
      </div>
    </div>
    <div class="project-visual aro-card__visual">
      <img src="{{ '/assets/images/aro-ecosystem.svg?v=4' | relative_url }}" alt="Aro ecosystem map: the marketplace catalogs separate agent, skill, and Agent Monitor plugins, while the Aro Management VS Code extension owns dispatch, model routing, and Preflight and Quality review gates">
      <span>Modular plugins · governed runtime · explicit review boundaries</span>
    </div>
    <nav class="aro-card__repositories" aria-label="Aro ecosystem repositories">
      <span>Repository map</span>
      <a href="https://github.com/UtopikPrompt/aro-marketplace">Marketplace</a>
      <a href="https://github.com/UtopikPrompt/aro-mgmt-for-copilot">Management</a>
      <a href="https://github.com/UtopikPrompt/aro-agents-for-copilot">Agents</a>
      <a href="https://github.com/UtopikPrompt/aro-skills-for-copilot">Skills</a>
      <a href="https://github.com/UtopikPrompt/aro-canvas-for-copilot">Agent Monitor</a>
      <a href="https://github.com/UtopikPrompt/aro-mgmt-for-copilot/blob/main/docs/self-improvement-roadmap.md">Evolution roadmap</a>
    </nav>
  </article>
</section>

<section class="portfolio-section portfolio-section--intro" id="projects">
  <div class="section-heading">
    <p class="section-kicker">Selected work</p>
    <h2>Architecture with a path to production</h2>
    <p>Three systems that combine cloud foundations, governed automation, and deployable AI infrastructure.</p>
  </div>

  <div class="project-grid">
    <article class="project-card project-card-featured">
      <div class="project-card__copy">
        <div class="project-card__top">
          <span class="project-card__label"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M12 3v3m0 12v3M3 12h3m12 0h3M5.6 5.6l2.1 2.1m8.6 8.6 2.1 2.1m0-12.8-2.1 2.1m-8.6 8.6-2.1 2.1"/><circle cx="12" cy="12" r="4"/></svg>Agentic automation</span>
          <span class="project-card__status">Kubernetes</span>
        </div>
        <h3>Codefactory</h3>
        <p>A governed, multi-service platform architecture for GitHub task intake, durable LangGraph workflow execution, and verified pull-request delivery through bounded, approval-gated operations.</p>
        <ul class="project-proof">
          <li>Three independently deployed services</li>
          <li>Durable event queue and idempotent processing</li>
          <li>Human gates, check validation, and least-privilege GitHub access</li>
        </ul>
        <div class="project-card__tags">
          <span>LangGraph</span><span>FastAPI</span><span>PostgreSQL</span><span>Kubernetes</span>
        </div>
        <div class="project-card__actions">
          <a class="project-card__cta project-card__cta--primary" href="https://github.com/UtopikPrompt/poc-gh-task">Explore architecture <span aria-hidden="true">→</span></a>
        </div>
      </div>
      <div class="project-visual">
        <img src="{{ '/assets/images/codefactory-flow.svg' | relative_url }}" alt="Codefactory architecture: GitHub Service owns project intake and GitHub writes, PostgreSQL stores durable events, LangGraph owns workflow execution, and the management portal reads both services">
        <span>Event-driven · governed · independently deployed</span>
      </div>
    </article>

    <article class="project-card">
      <div class="project-card__top">
        <span class="project-card__label"><svg aria-hidden="true" viewBox="0 0 24 24"><rect x="5" y="5" width="14" height="14" rx="2"/><path d="M9 9h6v6H9zM9 2v3m6-3v3M9 19v3m6-3v3M2 9h3m-3 6h3m14-6h3m-3 6h3"/></svg>Model infrastructure</span>
        <span class="project-card__status">Helm</span>
      </div>
      <h3>Inference Platform</h3>
      <p>Repeatable llama.cpp infrastructure with hardware-aware profiles, retained storage, OCI chart releases, and explicit operator ownership.</p>
      <div class="project-visual">
        <img src="{{ '/assets/images/inference-platform.svg?v=2' | relative_url }}" alt="Inference platform: validated Helm publication is consumed as an exact OCI version, then deployed as independent GPU and CPU profiles sharing retained model storage">
      </div>
      <div class="project-card__tags">
        <span>Helm</span><span>Kubernetes</span><span>llama.cpp</span><span>OCI</span>
      </div>
      <div class="project-card__actions">
        <a class="project-card__cta project-card__cta--primary" href="https://github.com/UtopikPrompt/inference-platform">Explore architecture <span aria-hidden="true">→</span></a>
      </div>
    </article>

    <article class="project-card">
      <div class="project-card__top">
        <span class="project-card__label"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M4 17h16a3 3 0 0 0 .6-5.9 6 6 0 0 0-11.4-2.3A4.2 4.2 0 0 0 4 17Z"/><path d="m10 13 2-2 2 2m-2-2v8"/></svg>Cloud foundation</span>
        <span class="project-card__status">Terraform</span>
      </div>
      <h3>AWS Platform Bootstrap</h3>
      <p>Credential-free GitHub Actions deployment foundations with repository-specific IAM roles and explicit permission tiers.</p>
      <div class="project-visual">
        <img src="{{ '/assets/images/aws-platform.svg?v=3' | relative_url }}" alt="AWS platform: Terraform creates OIDC, repository roles, and exports; GitHub Actions receives temporary credentials from AWS STS through a scoped IAM role">
      </div>
      <div class="project-card__tags">
        <span>AWS</span><span>Terraform</span><span>OIDC</span><span>IAM</span>
      </div>
      <div class="project-card__actions">
        <a class="project-card__cta project-card__cta--primary" href="https://github.com/UtopikCloudTools/platform-aws-bootstrap">Explore architecture <span aria-hidden="true">→</span></a>
      </div>
    </article>
  </div>
</section>

<section class="portfolio-section" id="expertise">
  <div class="section-heading">
    <p class="section-kicker">Architecture focus</p>
    <h2>From strategy to a deployable system</h2>
  </div>

  <div class="expertise-grid">
    <article>
      <div class="expertise-meta"><div class="expertise-icon"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M8 3h8v4H8zM4 9h6v4H4zm10 0h6v4h-6zM8 17h8v4H8zM7 7v5m10-5v5M7 13v2h10v-2"/></svg></div><span class="expertise-index">01</span></div>
      <h3>AI systems</h3>
      <p>Design agentic workflows, RAG systems, model-serving platforms, and governance boundaries that fit enterprise delivery constraints.</p>
      <div class="expertise-stack">LangGraph · FastAPI · Qdrant · PostgreSQL · llama.cpp</div>
    </article>
    <article>
      <div class="expertise-meta"><div class="expertise-icon"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M3 15a4 4 0 0 1 1.2-7.8A6 6 0 0 1 16 6a4.5 4.5 0 0 1 1 8.9"/><path d="m8 15 4-4 4 4m-4-4v10"/></svg></div><span class="expertise-index">02</span></div>
      <h3>Cloud platforms</h3>
      <p>Build hybrid-cloud architecture, infrastructure automation, container platforms, and secure GitHub-to-cloud delivery paths.</p>
      <div class="expertise-stack">AWS · Azure · Kubernetes · Helm · Terraform</div>
    </article>
    <article>
      <div class="expertise-meta"><div class="expertise-icon"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M12 3 4 6v6c0 5 3.4 8 8 9 4.6-1 8-4 8-9V6z"/><path d="m8.5 12 2.2 2.2 4.8-5"/></svg></div><span class="expertise-index">03</span></div>
      <h3>Engineering governance</h3>
      <p>Translate complex systems into clear service ownership, bounded APIs, observability, validation, and human approval gates.</p>
      <div class="expertise-stack">Platform boundaries · CI/CD · SRE · Security controls</div>
    </article>
  </div>
</section>

<section class="portfolio-section principles">
  <div class="section-heading section-heading--compact">
    <p class="section-kicker">How I build</p>
    <h2>Production thinking from the first diagram</h2>
  </div>
  <div class="principles-grid">
    <div><strong>Boundaries first</strong><p>Services own one responsibility and expose explicit contracts.</p></div>
    <div><strong>Guardrails by design</strong><p>Least privilege, bounded actions, validation, and approval are architecture—not cleanup.</p></div>
    <div><strong>Deployability over demos</strong><p>Every prototype is shaped by how it will be packaged, operated, upgraded, and recovered.</p></div>
  </div>
</section>

<section class="portfolio-section" id="ecosystem">
  <div class="section-heading">
    <p class="section-kicker">Open ecosystem</p>
    <h2>Building across focused engineering spaces</h2>
    <p>Organizations that separate cloud delivery, AI research, tooling, IoT, and experimental work.</p>
  </div>
  <div class="ecosystem-grid">
    <a href="https://github.com/UtopikPrompt"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M6 4h12v5H6zM4 13h6v7H4zm10 0h6v7h-6zM12 9v4"/></svg><strong>UtopikPrompt</strong><span>LLMs, agents, and AI platforms</span></a>
    <a href="https://github.com/UtopikCloudTools"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M4 17h16a3 3 0 0 0 .6-5.9 6 6 0 0 0-11.4-2.3A4.2 4.2 0 0 0 4 17Z"/><path d="m9 13 3-3 3 3"/></svg><strong>UtopikCloudTools</strong><span>Cloud automation and infrastructure</span></a>
    <a href="https://github.com/UtopikIO"><svg aria-hidden="true" viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M4 12h5m6 0h5M12 4v5m0 6v5M5.5 5.5l3 3m7 7 3 3m0-13-3 3m-7 7-3 3"/></svg><strong>UtopikIO</strong><span>IoT and embedded systems</span></a>
    <a href="https://github.com/CatTaler"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="m12 3 8 5v8l-8 5-8-5V8z"/><path d="m8 10 4 2 4-2m-4 2v5"/></svg><strong>CatTaler</strong><span>Cloud IoT and GenAI for sensing</span></a>
    <a href="https://github.com/UtopikCode"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="m8 6-6 6 6 6m8-12 6 6-6 6M14 3l-4 18"/></svg><strong>UtopikCode</strong><span>Software engineering libraries</span></a>
    <a href="https://github.com/UtopikLab"><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M9 3h6m-5 0v6l-5 9a2 2 0 0 0 1.8 3h10.4A2 2 0 0 0 19 18l-5-9V3"/><path d="M7 15h10"/></svg><strong>UtopikLab</strong><span>Research and experimentation</span></a>
  </div>
</section>

<section class="contact-panel" id="contact">
  <p class="section-kicker">Let’s build something useful</p>
  <h2>Need a clearer path from architecture to production?</h2>
  <p>I’m interested in cloud platform modernization, enterprise GenAI, agentic workflows, IoT systems, and technical leadership.</p>
  <div class="contact-panel__actions">
    <a href="mailto:steeveglambert@gmail.com">Email me</a>
    <a href="https://linkedin.com/in/steevegl">Connect on LinkedIn</a>
  </div>
</section>
