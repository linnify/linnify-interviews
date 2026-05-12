# Tech Lead — Linnify

## Despre rol

Tech Lead-ul este unul dintre cele mai complexe și responsabile roluri din Linnify. Lucrează cot la cot cu Product Manager-ul și cu clientul, conduce o echipă cross-funcțională și este responsabil de livrarea unei soluții software custom la calitatea, în timpul și în bugetul promise. Nu este "senior cu titlu" — este persoana care apără simultan interesul clientului, sănătatea codului și sustenabilitatea echipei.

---

## Responsabilități cheie

### 1. Arhitectură & Cloud

- Proiectează arhitectura end-to-end a soluției: backend, frontend, mobile, infrastructură.
- Decide ce servicii cloud să fie folosite și de ce — cu trade-offs explicite (cost, complexitate, scalabilitate, vendor lock-in, time-to-market).
- Stack-ul nostru principal este **Google Cloud** (Cloud Run, Cloud Functions, Firestore, Cloud SQL, Pub/Sub, GCS, Cloud Tasks, Identity Platform, etc.), dar gândirea trebuie să fie cloud-agnostic — TL-ul înțelege concepte (serverless, queueing, eventual consistency, scaling, IAM), nu doar produse.
- Cunoaște diferența dintre serverless și containere, când se folosește fiecare și la ce cost.
- Înțelege scalarea orizontală, retry/idempotency, observability (logs, metrics, traces), securitate la nivel de rețea și aplicație.

### 2. Hands-on Development (Full-stack)

- Poate prelua un feature end-to-end: design API → schemă DB → backend → web (React / Next.js) → mobile (React Native).
- Stack: **Node.js, TypeScript, React, Next.js, React Native**.
- Face code review riguros, dar pragmatic — nu blochează echipa pentru perfecționism.
- Scrie cod pe care alți seniori l-ar copia ca model.

### 3. Baze de date

- Modelare relațională și NoSQL — știe când să folosească fiecare și poate apăra alegerea.
- SQL avansat: query optimization, indexare strategică, citire planuri de execuție.
- Strategii de migrare zero-downtime, backfills sigure pe tabele mari, schema evolution.
- Trade-offs explicite: normalizare vs denormalizare, sharding, read replicas, caching.

### 4. Infrastructure as Code & DevOps

- **Terraform** pentru provisioning întregii infrastructuri — module reutilizabile, environments separate, state management responsabil.
- **GitHub Actions** pentru CI/CD: build, test, lint, deploy automatizat, environment gating, secret rotation.
- Secrets management, IAM cu principiul least-privilege, security scanning în pipeline.
- Strategii de deploy: blue/green, canary, feature flags — știe când e nevoie de care.

### 5. AI & Soluții Agentice

- Experiență concretă în construirea de soluții agentice **în producție** — nu doar prototipuri sau wrappere peste un LLM.
- Lucrează îndeaproape cu AI engineer-ul: împarte responsabilitățile clar, integrează agenții în produs, deține partea de inginerie a sistemului în jurul LLM-ului.
- Înțelege **evaluations** — online și offline, golden sets, regression testing pentru prompt-uri, dataset curation și versioning.
- **Traceability**: LangSmith, Langfuse, Phoenix sau echivalente — nu doar nume, ci folosire reală.
- **Prompt engineering**: știe când problema e prompt-ul și când e arhitectura din jurul lui.
- Familiar cu framework-uri agentice: LangChain / LangGraph, Claude Agent SDK, sau echivalente.
- Înțelege cost & latency optimization pentru aplicații LLM (caching, model routing, batching).

### 6. Productivitate cu unelte AI

- Folosește activ Claude Code, Cursor, Copilot sau echivalente — nu doar pentru autocomplete, ci pentru întreaga viață a dezvoltării: scaffolding, refactoring, debugging, code review, testare.
- Aduce metodologii noi în echipă care cresc viteza fără să sacrifice calitatea.
- Definește standardele pentru cum echipa folosește unelte AI (ce e ok, ce nu, ce trebuie revizuit uman).

### 7. Leadership & Delivery

- Comunică direct cu **clientul** și cu **PM-ul** — adaptează nivelul tehnic la audiență.
- Estimează realist, apără estimările cu argumente, dar negociază scope-ul când e necesar.
- Livrează în timeline-ul stabilit — **escaladează riscurile devreme**, nu în ultima săptămână.
- Proactiv: vine cu propuneri de îmbunătățire pentru cod, procese, tooling și le și implementează.
- Mentorizează echipa prin code review formator, pair sessions, sesiuni tehnice.

### 8. Tech Debt Management

- Nu lasă datoria tehnică să se acumuleze nedeclarată.
- O tratează ca pe orice altă lucrare prioritizată — backlog vizibil, alocare conștientă în fiecare sprint, justificare către client când e nevoie.
- Distinge între *tech debt deliberat și asumat* (luăm acum, plătim mai târziu, conștient) și *tech debt accidental* (din ignoranță sau lene) — și combate al doilea.

### 9. Pragmatism & Trade-offs

- Știe când să facă "perfect" și când să facă "good enough".
- Distinge între decizii reversibile și ireversibile — investește effort proporțional cu costul greșelii.
- Apără calitatea acolo unde contează (schemă DB, contracte API, securitate, observability) și acceptă compromis acolo unde nu contează (UI minor, refactor cosmetic, abstracții premature).
- Bias spre value pentru client, nu spre eleganță pentru ego.

---

## Profil ideal

- **6+ ani** experiență în inginerie software, din care minim **2 ani** într-un rol de lead.
- A livrat cel puțin **2-3 proiecte custom end-to-end** ca lead (nu doar contributor).
- Experiență concretă cu produse care au avut și componentă mobile, nu doar web.
- Cel puțin **un proiect real cu agenți AI** în producție sau aproape de producție.
- Confortabil cu unul din cloud providers — GCP preferat, AWS/Azure acceptabil dacă demonstrează fluență la nivel de concepte (nu doar produse).
- Comunicare clară în engleză — clienții noștri sunt internaționali.

---

## Anti-pattern (red flags)

- La fiecare întrebare arhitecturală răspunde "depinde" și nu poate articula concret când e împins.
- Are "AI / LLM" în CV dar nu poate explica un eval framework sau cum a măsurat calitatea unui agent.
- Nu face diferența între prototype și production code.
- Acuză tech debt-ul ca pe o problemă a "altora" dar nu a făcut nimic concret să-l combată.
- Vrea să rescrie totul de la zero ca primă reacție la o codebase existentă.
- Vorbește despre client doar prin filtrul PM-ului — nu a livrat niciodată direct.
- Nu folosește unelte AI în munca lui zilnică (sau le folosește superficial).
- "Cloud agnostic" în CV dar se pierde imediat ce iese din zona lui de confort.
