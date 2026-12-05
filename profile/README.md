<!-- Org profile README: lives in derham20/.github at profile/README.md. Images point at that repo's main branch. -->

<div align="center">

<a href="https://easiness-hence-peroxide.ngrok-free.dev">
  <img src="https://raw.githubusercontent.com/derham20/.github/main/profile/assets/banner.png" alt="Derham, Contract Intelligence Platform" width="100%">
</a>

<h3>Stop reading contracts. Start understanding them.</h3>

<p>
Derham reads every clause of a contract, checks it against <b>Algerian law</b> and your own policies,<br>
cites the legal basis of every finding, and carries the team from first draft to a signed decision.<br>
In <b>French</b>, <b>Arabic</b> or <b>English</b>.
</p>

<br>

<a href="https://easiness-hence-peroxide.ngrok-free.dev">
  <img src="https://raw.githubusercontent.com/derham20/.github/main/profile/assets/demo.png" alt="Live demo: click to open Derham in your browser" width="100%">
</a>

<h3>👉 <a href="https://easiness-hence-peroxide.ngrok-free.dev">easiness-hence-peroxide.ngrok-free.dev</a></h3>

<sub>Click the preview or the link to open the live app. On the first visit ngrok shows a notice: click <b>Visit Site</b>.</sub>

<br><br>

<a href="https://easiness-hence-peroxide.ngrok-free.dev"><img src="https://img.shields.io/badge/Live_demo-Open_Derham-ff9500?style=for-the-badge&labelColor=09090b" alt="Live demo"></a>
<a href="https://github.com/derham20/derham"><img src="https://img.shields.io/badge/Platform-derham-ff9500?style=for-the-badge&logo=github&logoColor=ff9500&labelColor=09090b" alt="Platform repository"></a>
<a href="https://github.com/derham20/data"><img src="https://img.shields.io/badge/Law_corpus-data-ff9500?style=for-the-badge&logo=github&logoColor=ff9500&labelColor=09090b" alt="Law corpus repository"></a>

<br><br>

<img src="https://raw.githubusercontent.com/derham20/.github/main/profile/assets/ig-tagline.png" width="32%" alt="Stop reading contracts. Start understanding them.">
<img src="https://raw.githubusercontent.com/derham20/.github/main/profile/assets/ig-platform.png" width="32%" alt="One platform, the whole lifecycle">
<img src="https://raw.githubusercontent.com/derham20/.github/main/profile/assets/ig-industries.png" width="32%" alt="Built for every industry">

</div>

<br>

## درهم · Derham

**Derham** (درهم, *dirham*, the coin) is a contract intelligence platform for Algerian organisations: financial
institutions, legal departments, corporate procurement and government entities. Contracts are governed by Algerian law,
amounts are in DZD, and the text may be French, Arabic or English. Derham is built for exactly that.

> **Upload → Analyse → Check against law and policy → Review → Approve → Sign**

<table>
  <tr>
    <td align="center" width="16%"><h2>17,939</h2><sub>Algerian law articles, searchable and cited</sub></td>
    <td align="center" width="16%"><h2>13</h2><sub>built-in Algerian policy packs</sub></td>
    <td align="center" width="16%"><h2>100%</h2><sub>planted violations caught, in FR, AR and EN</sub></td>
    <td align="center" width="16%"><h2>90%</h2><sub>right law article ranked first<br>(100% in the top 3)</sub></td>
    <td align="center" width="16%"><h2>~1 min</h2><sub>median compliance check per contract</sub></td>
    <td align="center" width="16%"><h2>3</h2><sub>languages, Arabic right to left</sub></td>
  </tr>
</table>

<sub>Numbers from the platform's AI benchmark (<code>apps/server/evals</code>), run on 5 December 2026. Details in
<a href="https://github.com/derham20/derham/blob/main/docs/benchmark.md">docs/benchmark.md</a>.</sub>

<img src="https://raw.githubusercontent.com/derham20/.github/main/profile/assets/divider.png" width="100%" alt="">

## What it does

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>01 · Reads any contract</h4>
      PDF, Word, text, or a photo or scan of the pages (OCR). Derham splits it into clauses in the contract's own
      words, recognises the kind of document and pulls out its key facts: parties, salary, rent, term…
    </td>
    <td width="50%" valign="top">
      <h4>02 · Checks it against the law</h4>
      Every clause is checked against Algerian law and your active policies. Each finding names its rule, cites its
      legal basis and proposes a fix; the contract gets a score and a verdict.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>03 · AI legal assistant</h4>
      Ask about Algerian law or one of your contracts. It searches the law corpus, answers with citations to the
      articles it actually read (each with its official link), and can propose edits you accept or reject.
    </td>
    <td valign="top">
      <h4>04 · Edit together</h4>
      A rich editor with live co-editing and each person's cursor. Every saved change is a version with its author;
      after an edit, only the clauses that changed are checked again.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>05 · Review, approve, sign</h4>
      Owners and legal reviewers compare the original with the version under review, then approve, reject or request
      changes clause by clause. Approved contracts are locked, signed and exported as PDFs that keep their look.
    </td>
    <td valign="top">
      <h4>06 · Policy library</h4>
      Import the shared Algerian policy packs (labour law, civil code, consumer protection, data protection,
      arbitration…) or write your own. The compliance check uses whatever is active.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>07 · Inside Microsoft Word</h4>
      A Word add-in brings the review into the document: compliance findings, clause navigation, rewrites as native
      Track Changes, and the grounded legal chat.
    </td>
    <td valign="top">
      <h4>08 · Secure by design</h4>
      AES-256-GCM encryption at rest with a key per organisation, roles enforced in SQL, a hash-chained audit log,
      and contracts that try to instruct the AI are flagged, never obeyed.
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/derham20/.github/main/profile/assets/dashboard.png" alt="Dashboard: contracts needing attention, compliance score, activity"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/derham20/.github/main/profile/assets/chat.png" alt="AI legal assistant"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Dashboard</b>: what needs attention, scores and the team's activity</sub></td>
    <td align="center"><sub><b>AI legal assistant</b>: answers cite what it found, nothing invented</sub></td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/derham20/.github/main/profile/assets/divider.png" width="100%" alt="">

## Repositories

| Repository | What it is | Stack |
|---|---|---|
| **[derham](https://github.com/derham20/derham)** | **The platform.** A monorepo with the web app, the API, the Word add-in and the law scraper. Everything a user touches. | React 19 · TypeScript · FastAPI · PostgreSQL + pgvector · Redis · Docker |
| **[data](https://github.com/derham20/data)** | **The Algerian law corpus.** Crawls the Ministry of Justice portal and the Journal officiel, OCRs the scans, cuts the texts into articles (Arabic + French) and writes the structured rules the compliance check runs on. | Python · PyMuPDF · Tesseract OCR · SQLite → PostgreSQL + pgvector |
| **[cncr-sync-engine](https://github.com/derham20/cncr-sync-engine)** | **The company register sync** (proof of concept). Signs in to the official trade register (CNRC / SIDJILCOM) and collects company records (name, RC number, wilaya, status) so Derham knows the parties it reads about. | Python · requests · BeautifulSoup · SQLAlchemy · uv |

<details>
<summary><b>Inside <code>derham</code></b></summary>
<br>

```
apps/client/        React app: contracts, rich editor, review, assistant, dashboard (EN · FR · AR, light · dark)
apps/server/        FastAPI API: analysis pipeline, compliance, legal corpus, chat, co-editing, security
  sql/              schema, typed queries (sqlc) and migrations
  evals/            the AI benchmark
apps/word-addin/    Microsoft Word taskpane add-in (Office.js)
tools/lawscraper/   builds the law corpus from the official publishers
docs/               PRD, deployment, encryption, benchmark, AI pipelines
```

</details>

## Architecture

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#09090b", "primaryBorderColor": "#ff9500", "lineColor": "#ff9500", "secondaryColor": "#fff5e6", "tertiaryColor": "#eff2f9", "clusterBkg": "#eff2f9", "clusterBorder": "#d4d4d8", "fontFamily": "Inter, sans-serif"}}}%%
flowchart LR
    U(["Browser"]) -->|HTTPS| T["ngrok tunnel"]
    W(["Microsoft Word<br/>add-in"]) -->|HTTPS| T
    T --> N["nginx<br/>React app · /api"]

    subgraph S["Derham platform · internal Docker network"]
        N --> A["FastAPI<br/>REST · SSE · WebSockets"]
        A --> P[("PostgreSQL 17<br/>+ pgvector")]
        A --> R[("Redis 7<br/>jobs · sessions · cache")]
        A --> F[("RustFS<br/>S3 file store")]
    end

    A -->|HTTPS| L["Language model<br/>OpenAI-compatible"]
    A -->|HTTPS| E["Embeddings"]

    subgraph D["Data sources"]
        C["data<br/>law corpus + rules"]
        K["cncr-sync-engine<br/>company register"]
    end

    C -. "17,939 articles<br/>+ embeddings" .-> P
    K -. "company records" .-> P
```

**The analysis pipeline.** Extraction (the model marks where clauses start, the text is cut there, so a clause is always
the contract's own words) → key facts for that kind of document → compliance check (rules selected by code from their
scope, matched to clauses by the model, one verdict per clause citing its legal basis) → a score weighted by severity.
Verdicts are cached by clause text, so an edit only re-checks what changed.

**The assistant** is agentic retrieval: a hybrid search (vectors + full text) of the law corpus, then the model answers
and may call read-only tools to search again, open an article, or look at the user's contracts and policies. Sources are
built from the articles actually retrieved, never from links the model writes.

**The model is configuration, not code.** The language model and the embeddings are any OpenAI-compatible API, swapped
with a restart: a hosted provider today, a no-retention or self-hosted model tomorrow.

## Tech stack

<p>
  <b>Client</b>&nbsp;
  <img src="https://img.shields.io/badge/React_19-09090b?style=flat-square&logo=react&logoColor=ff9500" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-09090b?style=flat-square&logo=typescript&logoColor=ff9500" alt="TypeScript">
  <img src="https://img.shields.io/badge/TanStack-09090b?style=flat-square&logo=reactquery&logoColor=ff9500" alt="TanStack Router and Query">
  <img src="https://img.shields.io/badge/Tailwind_v4-09090b?style=flat-square&logo=tailwindcss&logoColor=ff9500" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/TipTap_+_Yjs-09090b?style=flat-square&logo=tiptap&logoColor=ff9500" alt="TipTap and Yjs">
  <img src="https://img.shields.io/badge/Vite-09090b?style=flat-square&logo=vite&logoColor=ff9500" alt="Vite">
  <img src="https://img.shields.io/badge/Office.js-09090b?style=flat-square&logoColor=ff9500" alt="Office.js">
</p>
<p>
  <b>Server</b>&nbsp;
  <img src="https://img.shields.io/badge/Python_3.13-09090b?style=flat-square&logo=python&logoColor=ff9500" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-09090b?style=flat-square&logo=fastapi&logoColor=ff9500" alt="FastAPI">
  <img src="https://img.shields.io/badge/sqlc-09090b?style=flat-square&logoColor=ff9500" alt="sqlc">
  <img src="https://img.shields.io/badge/WeasyPrint-09090b?style=flat-square&logoColor=ff9500" alt="WeasyPrint">
  <img src="https://img.shields.io/badge/uv-09090b?style=flat-square&logo=uv&logoColor=ff9500" alt="uv">
</p>
<p>
  <b>Data</b>&nbsp;
  <img src="https://img.shields.io/badge/PostgreSQL_17-09090b?style=flat-square&logo=postgresql&logoColor=ff9500" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/pgvector-09090b?style=flat-square&logoColor=ff9500" alt="pgvector">
  <img src="https://img.shields.io/badge/Redis_7-09090b?style=flat-square&logo=redis&logoColor=ff9500" alt="Redis">
  <img src="https://img.shields.io/badge/RustFS_(S3)-09090b?style=flat-square&logo=rust&logoColor=ff9500" alt="RustFS">
  <img src="https://img.shields.io/badge/Tesseract_OCR-09090b?style=flat-square&logoColor=ff9500" alt="Tesseract OCR">
</p>
<p>
  <b>Ops</b>&nbsp;
  <img src="https://img.shields.io/badge/Docker_Compose-09090b?style=flat-square&logo=docker&logoColor=ff9500" alt="Docker Compose">
  <img src="https://img.shields.io/badge/nginx-09090b?style=flat-square&logo=nginx&logoColor=ff9500" alt="nginx">
  <img src="https://img.shields.io/badge/ngrok-09090b?style=flat-square&logo=ngrok&logoColor=ff9500" alt="ngrok">
  <img src="https://img.shields.io/badge/GitHub_Actions-09090b?style=flat-square&logo=githubactions&logoColor=ff9500" alt="GitHub Actions">
</p>

## Security

| Layer | What protects it |
|---|---|
| **Access** | Roles (owner, legal reviewer, member) enforced in SQL by every query; organisations isolated; out-of-reach contracts answer "not found" |
| **Accounts** | Argon2id passwords, constant-time sign-in, `HttpOnly` session cookies, rate limits on sign-in, the AI and uploads |
| **Data at rest** | AES-256-GCM on contracts, clauses, findings, versions, chats and every file; master key → one key per organisation → one key per file; rotation without downtime |
| **The AI** | Untrusted text cleaned before any model reads it; hidden or AI-aimed text detected in EN, FR and AR and reported; the assistant's tools only read; the law corpus only from official sources |
| **Audit** | A hash-chained activity log per organisation; logs never quote contracts |

<br>

<div align="center">

<a href="https://easiness-hence-peroxide.ngrok-free.dev"><img src="https://img.shields.io/badge/Try_Derham-Live_demo-ff9500?style=for-the-badge&labelColor=09090b" alt="Try the live demo"></a>

<br><br>

<img src="https://raw.githubusercontent.com/derham20/.github/main/profile/assets/coin.png" width="44" alt="Derham coin">

**Derham** · درهم · Contract Intelligence Platform<br>
<sub>AI findings support a decision; they are not legal advice. Each one cites its legal basis so a lawyer can verify it.</sub>

</div>

<img src="https://raw.githubusercontent.com/derham20/.github/main/profile/assets/pattern.png" width="100%" alt="">
