# Plan Interviu — Tech Lead (Linnify)

## Setup

- **Durată**: 60-90 min (planul detaliat e pentru 90 min; varianta scurtă la final)
- **Format**: discuție + whiteboard ușor (system design + schemă DB)
- **Intervievatori**: 2 persoane
- **Focus**: **70% tehnic, 30% leadership**
- **Limba**: română sau engleză, după preferința candidatului (englezul e bonus — îi testează comunicarea cu clienții)

## Împărțirea rolurilor între intervievatori

- **Intervievator A** (tehnic principal): arhitectură cloud, baze de date, DevOps
- **Intervievator B** (tehnic secundar + soft skills): AI/agentic, leadership, întrebări situaționale

> Important: stabiliți înainte cine începe fiecare secțiune. Nu vorbiți unul peste altul. Cealalată persoană ia notițe și intervine doar pentru întrebări de follow-up.

---

## Ce vrem să aflăm (rezumat)

1. Gândește cloud-agnostic? (concepte, nu produse)
2. Poate apăra trade-offs concret, nu cu "depinde"?
3. A construit agenți AI **în producție**, cu eval framework real?
4. Are exemple concrete de leadership — sau doar fraze generice?
5. Cum tratează tech debt-ul în practică?
6. Folosește unelte AI în munca lui zi de zi?

---

## Plan minut-cu-minut (varianta 90 min)

### 1. Intro & context (5 min) — Intervievator A

- Prezentări scurte din partea voastră (cine ești, ce faci la Linnify).
- **Întrebare deschidere**: *"Povestește-mi pe scurt despre cea mai complexă soluție pe care ai construit-o ca lead — context, stack, echipa, durata, ce ai învățat."*
- Ascultă activ — **notează exemplele pe care le menționează**, vei reveni la ele pe parcurs ("ai spus mai devreme că ai folosit X — cum ai decis?").

---

### 2. System Design & Cloud (25 min) — Intervievator A

**Exercițiu (whiteboard)**:

> "Trebuie să construim un SaaS multi-tenant pentru un client B2B. Are web (Next.js), mobile (React Native), backend Node/TypeScript. Așteptăm **50k utilizatori în primele 6 luni**, scalare la **500k în anul 2**. Câteva feature-uri cheie: autentificare cu SSO, dashboard cu date în timp real, export rapoarte, notificări push & email. Arhitectează-l. Poți alege cloud-ul, dar argumentează."

Lasă-l să deseneze pe whiteboard sau pe Excalidraw/tldraw partajat. **Nu-l întrerupe în primele 5-7 minute** — vrei să vezi cum gândește singur.

Apoi probează pe:

- **Compute**: Cloud Run vs GKE vs Cloud Functions (sau Lambda/ECS/Fargate dacă alege AWS) — *de ce alegerea lui?*
- **Database**: relațional (Cloud SQL / RDS / Aurora) vs document (Firestore / DynamoDB) vs hibrid — *cum a decis?*
- **Multi-tenancy**: schema per tenant, row-level (RLS), sau separare fizică? Trade-offs?
- **Auth**: build vs buy? Firebase Auth, Auth0, Cognito, Clerk?
- **Comunicare async**: Pub/Sub, Cloud Tasks, SQS, queue-uri custom?
- **File storage & CDN**: GCS + Cloud CDN, S3 + CloudFront?
- **Real-time**: WebSockets, SSE, polling, Firebase Realtime, Ably?
- **Observability**: ce monitorizează, cu ce, ce alerte are?

**Pivot critic** (verifică gândirea cloud-agnostic):

> *"Dacă mâine clientul ne cere să mutăm totul pe GCP (presupunând că a propus AWS) — ce mapezi 1-la-1 și ce ai schimba?"*

Dacă a făcut design-ul direct pe GCP, întreabă invers — pe AWS.

**Trade-offs explicite**:

> *"Care e decizia pe care ai luat-o aici și care s-ar putea să te coste în viitor? De ce ai luat-o totuși?"*

**Semnale pozitive**:
- Începe cu **cerințe**, nu cu tehnologii.
- Numește **costuri și complexitate**, nu doar capabilități.
- Are păreri puternice dar admite când nu știe.
- Distinge clar între **MVP** și **scale point**.
- Pune întrebări despre constrângeri (buget, echipa, timeline) — nu presupune.

**Semnale negative**:
- Sare direct la Kubernetes / microservicii pentru orice.
- Nu vorbește deloc despre cost.
- "Cloud agnostic" în CV dar se pierde imediat pe GCP.
- Construiește o arhitectură mult prea complexă pentru cerințe.

---

### 3. Baze de date (12 min) — Intervievator A

**Exercițiu (whiteboard)**:

> "În SaaS-ul de mai sus, proiectează schema pentru un sistem de notificări: utilizatori, proiecte, channel-uri (email, push, in-app), preferințe per user, delivery status, retry policy."

Probează pe:
- **Indexare**: ce coloane indexează și de ce? Composite indexes?
- **Soft delete & GDPR**: cum gestionează un "right to be forgotten"?
- **Migrare hard**: *"Tabela `notifications` are 50M rows în producție. Trebuie să adaugi o coloană NOT NULL. Cum o faci fără downtime?"* (caut: add nullable → backfill batched → set default → not null constraint)
- **NoSQL alternative**: *"Ai folosi vreodată Firestore pentru asta? Pentru ce parte da, pentru ce parte nu?"*
- **Retry & idempotency**: cum modelează retry-urile la livrare?

**Semnale pozitive**: vorbește despre indexare ca trade-off (write cost vs read speed), are strategie clară pentru migrare progresivă, separă storage-ul "hot" de "cold".

---

### 4. AI & Soluții Agentice (15 min) — Intervievator B

**Deschidere**:

> *"Spune-mi despre un agent AI pe care l-ai construit. Nu un demo de hackathon — ceva ce a ajuns în producție sau aproape de producție."*

Lasă-l să povestească 2-3 minute, apoi **sapă adânc**:

- **Arhitectura agentului**: ce tools avea? Memory? Planning loop? Single-agent sau multi-agent?
- **Evaluations**: *"Cum măsurai dacă agentul devine mai bun sau mai rău? Online sau offline? Cine făcea dataset-ul?"* (caut: golden set, regression suite, LLM-as-judge calibrat uman)
- **Versioning prompt-uri**: cum gestiona schimbările? Cum dădea rollback?
- **Decizia prompt vs cod**: *"Când ai zis 'asta e problemă de prompt' vs 'asta e problemă de arhitectură'?"*
- **Cost & latency**: cum a optimizat? Caching? Model routing (Haiku pentru clasificare, Opus pentru reasoning)? Batching?
- **Colaborare cu AI engineer**: cine deținea ce? Cum împărțeau munca?
- **Tracing**: *"Cu ce făceai trace? Și ce te-a învățat trace-ul ăla?"* (caut: LangSmith, Langfuse, Phoenix, OpenTelemetry pentru LLM)
- **Failure modes**: ce eșecuri reale a văzut în producție și cum le-a gestionat?
- **Unelte AI în echipă**: *"Cum folosește echipa ta Claude Code / Cursor / Copilot? Dă-mi un exemplu concret de workflow."*

**Red flag**: răspunsuri generice gen "am pus un wrapper peste GPT-4 și am făcut un chatbot". Lipsa unei discuții despre eval-uri = lipsă de experiență reală.

**Verde**: vorbește despre **eval suite versionat**, **prompt registry**, **fallback chains**, **structured outputs cu retry**, **observability dedicat LLM**.

---

### 5. DevOps & Infrastructure (10 min) — Intervievator A

Mai degrabă rapid-fire — vrei să vezi că are scenariile interiorizate, nu să sape în detaliu:

- *"Proiect nou — Terraform de la zero. Cum structurezi modulele? Cum separi environments? State unde-l ții?"*
- *"GitHub Actions — descrie-mi pipeline-ul tău standard pentru un serviciu Node + Next.js: ce job-uri, în ce ordine, ce gate-uri?"*
- *"Secrets management — cum?"* (caut: Secret Manager / Parameter Store, nu .env în repo, rotation policy)
- *"Strategii de deploy — când folosești canary vs blue/green vs feature flags?"*
- *"Când e Terraform overkill și folosești altceva (Pulumi, scripturi, console manual)?"*

---

### 6. Leadership & Delivery (15 min) — Intervievator B

**Scenarii concrete** (nu întrebări generice — situații care îl forțează să se angajeze la o decizie):

#### Scenariu 1 — Scope creep
> "Suntem la jumătatea proiectului. Clientul vine cu o cerință nouă care ar muta deadline-ul cu 3 săptămâni. PM-ul e gata să accepte. Ce faci concret, pas cu pas?"

*Caut*: cuantifică impactul, prezintă alternative (trade scope?), nu se ascunde după PM, comunică direct cu clientul, protejează echipa.

#### Scenariu 2 — Tech debt
> "Echipa ta livrează feature-uri rapid, dar de 3 sprinturi observi că velocity-ul scade pentru că codul devine fragil. Ce faci concret luni dimineață?"

*Caut*: măsoară concret (nu doar gut feeling), creează backlog vizibil, alocă procent din sprint, comunică către PM/client cu impact business.

#### Scenariu 3 — Junior problem
> "Un junior din echipa ta face PR-uri cu probleme repetitive — naming inconsistent, lipsă teste, decizii arhitecturale slabe. Cum abordezi?"

*Caut*: 1-on-1 înainte de a escalada, pair programming, mentoring structurat, nu rejection rece pe PR, follow-up vizibil.

#### Scenariu 4 — Estimare ratată
> "Ai estimat un feature la 2 săptămâni. La sfârșitul săptămânii 1, e clar că e 4. Când și cum comunici cu clientul?"

*Caut*: **imediat ce știe**, nu la sfârșit; vine cu opțiuni (reduce scope, schimbă deadline, adaugă resurse); își asumă responsabilitatea.

#### Scenariu 5 — Improvement proactiv
> "Dă-mi un exemplu concret de metodologie, tool sau proces pe care l-ai introdus tu în echipa ta. Cum ai vândut ideea? Ce impact a avut?"

*Caut*: exemplu specific cu metrici (timp economisit, bug-uri reduse, satisfacție echipă), nu fraze generice.

**Semnale pozitive**: are exemple specifice cu nume, date, rezultate; vorbește despre comunicare timpurie; asumă responsabilitate; prioritizează interesul clientului fără să-și sacrifice echipa.

**Semnale negative**: răspunsuri abstracte ("ar trebui să comunicăm cu clientul"); dă vina pe alții (PM, junior, client); nu are exemple cu nume și impact concret.

---

### 7. Întrebările candidatului & închidere (5-8 min) — A & B

Ce întrebări pune **el** ne spune mult despre ce-l motivează:

- Întrebări despre **echipă, procese, cum lucrăm cu clienții, ce stack folosim** = bun.
- Întrebări despre **roadmap-ul tehnic, cum gestionăm tech debt, cum decidem când să folosim AI** = excelent.
- Doar despre salariu și beneficii = OK dar e un semnal că nu a venit pregătit.
- Zero întrebări = red flag (nu e curios sau nu și-a făcut temele).

Închideți cu: când îi dați feedback, pași următori.

---

## Variantă scurtă (60 min)

| Secțiune | Timp |
|----------|------|
| Intro | 3 min |
| System Design | 20 min |
| Baze de date | 7 min |
| AI & Agentic | 12 min |
| DevOps | 5 min (doar întrebări scurte, fără whiteboard) |
| Leadership (2 scenarii din 5) | 8 min |
| Întrebările lui | 5 min |

Renunță la scenariile 3 și 5 din leadership dacă timpul e scurt — păstrează scope creep, tech debt și estimare ratată.

---

## Grid de scoring (completați separat după interviu)

Scor 1 (slab) → 5 (excelent) pentru fiecare arie:

| Arie | 1 | 3 | 5 |
|------|---|---|---|
| **Arhitectură & cloud** | Nu argumentează, lock-in pe un singur cloud | Cunoaște GCP, înțelege trade-offs simple | Cloud-agnostic, trade-offs cu cost & complexitate, anticipează scale |
| **Baze de date** | SQL de bază, fără strategii migrare | Indexare, normalizare, migrare cu downtime | Strategii zero-downtime, alegeri multi-DB justificate |
| **AI / Agentic** | Doar wrapper peste API LLM | Cunoaște evals la nivel teoretic | A livrat agenți în prod cu eval framework, prompt registry, tracing real |
| **Full-stack hands-on** | Doar backend sau doar frontend | Poate face și/și cu ezitare | Confortabil end-to-end inclusiv mobile |
| **DevOps (Terraform, CI/CD)** | Doar a folosit pipeline-uri existente | A scris CI/CD pentru proiecte mici | A proiectat infra Terraform pentru proiecte complexe |
| **Pragmatism / trade-offs** | "Trebuie făcut bine" sau "trebuie făcut rapid", fără nuanță | Recunoaște trade-offs când e împins | Articulează trade-offs proactiv, bias spre value |
| **Leadership & delivery** | Vorbește abstract | Are câteva exemple | Exemple concrete pe scope, tech debt, junior dev, estimări |
| **Comunicare cu client** | Nu a interacționat direct | Limitat, prin PM | A livrat soluții direct cu clientul, gestionează escalări |
| **Proactivitate** | Așteaptă să i se spună | A introdus 1-2 lucruri | Are obicei de a propune & implementa îmbunătățiri |

**Total / 45**:
- **≥ 36 fără red flags**: ofertă (sau ne grăbim la ofertă)
- **28 – 35**: discuție internă, eventual interviu suplimentar
- **< 28**: pas

---

## Red flags consolidate (de bifat după interviu)

- [ ] La majoritatea întrebărilor arhitecturale răspunde "depinde" fără să poată decide când e împins
- [ ] Pune AI / cloud în CV dar nu poate da exemple concrete în producție
- [ ] Vorbește despre tech debt teoretic dar n-a făcut nimic concret să-l combată
- [ ] Vrea să rescrie totul de la zero ca primă reacție
- [ ] Comunicare directă cu client = inexistentă sau evitată
- [ ] Nu folosește unelte AI în munca lui zilnică
- [ ] Nu pune întrebări la final sau pune doar despre beneficii

---

## Note pentru intervievatori (înainte)

1. **Recitiți rolul** (`tech-lead-role-linnify.md`) cu 10 minute înainte.
2. **Decideți cine pornește ce secțiune**.
3. **Pregătiți whiteboard / Excalidraw / tldraw** — un instrument partajabil pentru system design.
4. **Notițe separate** — fiecare intervievator notează independent; comparați după.
5. **Nu confirmați răspunsurile** în timpul interviului — un "exact!" îl face să se relaxeze și nu mai aflați adâncimea.
6. **Lăsați tăcere** — după ce răspunde, mai așteptați 2-3 secunde. Adesea adaugă singur informația cea mai utilă.
