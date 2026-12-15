<p align="center">
  <img src="assets/avatar.png" width="104" height="104" alt="Fixplay">
</p>

<h1 align="center">Fixplay</h1>

<p align="center">
  <strong>Reparaturplattform für Konsolen, Controller und Smartphones</strong><br>
  Königslutter am Elm · <a href="https://fixplay.de">fixplay.de</a> · <a href="https://partners.fixplay-intranet.de">partners.fixplay-intranet.de</a>
</p>

<p align="center">
  <img alt="Backend" src="https://img.shields.io/badge/Backend-Go%201.26-00ADD8?logo=go&logoColor=white">
  <img alt="Kundensite" src="https://img.shields.io/badge/Kundensite-Nuxt%204-00DC82?logo=nuxtdotjs&logoColor=white">
  <img alt="Admin und Partner" src="https://img.shields.io/badge/Admin%20%26%20Partner-Vue%203-42B883?logo=vuedotjs&logoColor=white">
  <img alt="Desktop" src="https://img.shields.io/badge/Desktop-Tauri%20v2-24C8DB?logo=tauri&logoColor=white">
  <img alt="Datenbank" src="https://img.shields.io/badge/Daten-MongoDB-47A248?logo=mongodb&logoColor=white">
  <a href="https://github.com/orgs/fixplay-orga/packages"><img alt="Packages" src="https://img.shields.io/badge/Packages-GHCR-2496ED?logo=docker&logoColor=white"></a>
  <img alt="Deployment" src="https://img.shields.io/badge/Deployment-Coolify-6B4FBB">
</p>

---

Fixplay verbindet die Werkstatt mit Kunden, Partnern und dem eigenen
Werkstatt-Alltag — von der öffentlichen Website über die Auftragsabwicklung im
Backoffice bis zur Hardware-Diagnose auf dem Werktisch:

- **Kundenshop und Reparaturannahme** auf [fixplay.de](https://fixplay.de):
  Preisanfrage, Auftrag, Versand, Zahlung, Statusverfolgung und aktuelle
  Kampagnen-Banner.
- **Backoffice** für Werkstatt, Lager, Rechnungen, eBay-Angebote (anlegen,
  veröffentlichen, beenden) und Etikettendruck — im Browser und als
  Android-App, im Produktivbetrieb nur über VPN erreichbar.
- **Partner-Portal** unter
  [partners.fixplay-intranet.de](https://partners.fixplay-intranet.de) für
  Sucher und Vertrieb mit eigenen Rechten und Sichtbarkeiten.
- **diagnoseTool** für NOR-Flash, UART, I²C und Controller-Diagnose direkt an
  der Werkbank — ohne Cloud-Zwang.

## Ein Blick auf die Plattform

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/home.png" alt="Fixplay Startseite"><br>
      <sub><strong>fixplay.de</strong> — Reparatur, Refurbished-Shop und aktuelle Kampagnen</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/service-finder.png" alt="Preisanfrage im Service-Finder"><br>
      <sub><strong>Preisanfrage</strong> — Marke → Gerät → Modell → Leistungen</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/diagnosetool.png" alt="diagnoseTool"><br>
      <sub><strong>diagnoseTool</strong> — NOR-Flash, UART, I²C und Controller-Tests</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/admin-login.png" alt="Fixplay Administration"><br>
      <sub><strong>Administration</strong> — Werkstatt, Lager und Rechnungen (VPN)</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="assets/screenshots/partners.png" alt="Fixplay Partner-Portal"><br>
      <sub><strong>Partner-Portal</strong> — Suchaufträge, gemeldete Deals und Richtpreise; Zugang nur für freigegebene Partner</sub>
    </td>
  </tr>
</table>

## Systemüberblick

```mermaid
flowchart LR
  subgraph Kunden["Öffentlich"]
    WEB["fixplay.de<br/>Nuxt 4 · Nitro-BFF"]
    PARTS["Partner-Portal<br/>partners.fixplay-intranet.de<br/>Vue 3 · Firebase Auth"]
  end

  subgraph Intern["Intern (VPN)"]
    ADMIN["Admin-Dashboard<br/>Vue 3 · Capacitor (Android)"]
    QL["QL-700 Printserver<br/>Etiketten"]
  end

  subgraph Backend["Go-Backend"]
    PUB["Public API :7000<br/>Firebase JWT"]
    ADM["Admin API :7100<br/>Basic Auth · VPN"]
  end

  subgraph Daten["Daten & Integrationen"]
    DB[("MongoDB")]
    PAY["Mollie<br/>Zahlungen"]
    SHIP["Sendcloud / DHL<br/>Versand"]
    S3["Eigener S3-Speicher<br/>Dokumente"]
    BROWSE["eBay Browse<br/>Sourcing"]
    SELL["eBay Sell<br/>Angebote"]
    KI["KI-Bewertung<br/>Sourcing-Eval"]
  end

  SCR["Kleinanzeigen-Sourcing<br/>Go · Vue 3 · lokal"]
  SCRDB[("MongoDB<br/>lokal")]
  KLZ["kleinanzeigen.de"]
  SCRKI["KI-Bewertung<br/>OpenAI-kompatibel"]

  TOOL["diagnoseTool<br/>Tauri v2"]
  HW["Werkstatt-Hardware<br/>flashrom · CH341A · UART · DualSense"]

  WEB --> PUB
  PARTS --> PUB
  ADMIN --> ADM

  PUB --> DB
  ADM --> DB
  PUB --> PAY
  PUB --> S3
  PUB --> SELL
  ADM --> SHIP
  ADM --> BROWSE
  ADM --> SELL
  ADM --> KI

  ADMIN --> QL

  SCR --> KLZ
  SCR --> SCRDB
  SCR --> SCRKI

  TOOL -->|lokal, ohne Cloud| HW
```

**Kurz erklärt**

- Beide APIs teilen sich den Go-Code (`internal/`), laufen aber als getrennte
  Binaries mit eigenen Ports, Auth-Verfahren und Deployments — der öffentliche
  Traffic erreicht nie die Admin-API.
- Der Nitro-BFF des Kundenshops kapselt die Public API: Der Browser ruft
  ausschließlich `/bff/*` auf und kennt weder API-URL noch rohe
  Upstream-Fehler. Die Anmeldung läuft über das Firebase Web SDK im Browser;
  den Firebase-ID-Token leitet der BFF als `Authorization`-Header weiter,
  verifiziert wird er erst in der Go-API.
- diagnoseTool arbeitet vollständig lokal: Rust-Traits trennen Hardwarezugriff
  von der UI, Mock-Implementierungen erlauben Tests und Entwicklung ohne
  angeschlossenes Gerät.
- Das Kleinanzeigen-Sourcing ist ein eigenständiges internes Tool mit eigener
  lokaler MongoDB und eigener KI-Anbindung; es läuft per Docker Compose und ist
  nicht Teil der produktiven Deployments.

## Repositories

| Repository | Zweck | Stack | Auslieferung |
|---|---|---|---|
| [`fixplay-backend`](https://github.com/fixplay-orga/fixplay-backend) | Public API (`:7000`, Firebase JWT) und Admin API (`:7100`, Basic Auth) | Go 1.26 · Echo · MongoDB | Images `fixplay-public-api` / `fixplay-admin-api` (`v*`, `latest`); GitHub Release mit `openapi-public.yaml` |
| [`fixplay-frontend`](https://github.com/fixplay-orga/fixplay-frontend) | Kundenshop und Reparaturplattform auf fixplay.de | Nuxt 4.6 · Vue 3.5 · Nitro-BFF · OpenAPI-Contract (Version + SHA256 gepinnt) | Image `fixplay-frontend` (`web-v*`, `latest`) |
| [`fixplay-frontend-admin`](https://github.com/fixplay-orga/fixplay-frontend-admin) | Admin-Dashboard im Browser und als Android-App | Vue 3 · PrimeVue 3 · Capacitor 7 | Image `fixplay-frontend-admin` (`web-v*`, `latest`); Android-APK `v1.0.N` bei Push auf `master` |
| [`fixplay-frontend-partners`](https://github.com/fixplay-orga/fixplay-frontend-partners) | Partner-Portal unter partners.fixplay-intranet.de | Vue 3 · Vite · Firebase Auth | Image `fixplay-frontend-partners` (`web-v*`, `latest`) |
| [`fixplay-backup`](https://github.com/fixplay-orga/fixplay-backup) | Wartungs- und Ausweichseite für fixplay.de | Statisches HTML · nginx | Image `fixplay-backup` (`v*`, `latest`, `main`, `sha-*`) |
| [`fixplay-diagnoseTool`](https://github.com/fixplay-orga/fixplay-diagnoseTool) | Desktop-Tool für NOR-Flash, UART, I²C und Controller-Diagnose | Tauri v2 · Rust · Svelte 5 | GitHub Releases (Windows/Linux) · AUR · `latest.json` |
| [`fixplay-kleinanzeigen-scraper`](https://github.com/fixplay-orga/fixplay-kleinanzeigen-scraper) | Internes Kleinanzeigen-Sourcing inkl. KI-Bewertung | Go · Echo · MongoDB · Vue 3 · PrimeVue 3 | Lokal per Docker Compose (keine Images/Releases) |
| [`ql700-printserver`](https://github.com/fixplay-orga/ql700-printserver) | Etikettendruck-Server für den Brother QL-700 | Python · FastAPI · pyusb | systemd auf Raspberry Pi 3 (nur im VPN erreichbar) |
| [`.github`](https://github.com/fixplay-orga/.github) | Organisationsprofil und Community-Dateien | Markdown | GitHub |

Default-Branches: `main` in Backend, Frontend, Partner-Portal, Backup,
diagnoseTool, Scraper und `.github`; `master` in Admin, QL-700 und den
Legacy-Repos.

Archiviert: [`fixplay-frontend-legacy`](https://github.com/fixplay-orga/fixplay-frontend-legacy)
(Vue-3-Kundenshop) und
[`fixplay-backend-legacy`](https://github.com/fixplay-orga/fixplay-backend-legacy)
(Java/Javalin-Backend) — bleiben als Referenz und für die Datenhistorie
erhalten.

## Releases, Container-Images und der Packages-Tab

Nur die Web-Dienste werden als Container-Images nach GHCR gebaut und über
Coolify ausgeliefert. Der Ablauf für sie ist derselbe:

```mermaid
flowchart LR
  TAG["Git-Tag<br/>v* bzw. web-v*"] --> CI["GitHub Actions<br/>Tests · Build"]
  CI --> GHCR["GHCR<br/>ghcr.io/fixplay-orga/…<br/>Tag + latest"]
  CI --> REL["GitHub Release<br/>OpenAPI-Asset bzw. Notes"]
  GHCR -->|pull| DEPLOY["Coolify<br/>Redeploy der Resources"]
```

- **Backend (`v*`):** Images `fixplay-public-api` und `fixplay-admin-api`
  (Tag + `latest`); der GitHub Release enthält `openapi-public.yaml`.
- **Web-Frontends (`web-v*`):** je ein Image (Tag + `latest`) und ein GitHub
  Release mit Notes (`--latest=false`, damit der APK-Updater das Admin-APK
  findet).
- **Backup:** Image bei jedem Push auf `main` (`latest`, `main`, `sha-*`) und
  bei `v*`-Tags; kein eigenes GitHub Release.
- **Admin-APK:** eigener Workflow bei jedem Push auf `master`, GitHub Release
  `v1.0.N`.
- **diagnoseTool (`v*`):** GitHub Releases (Windows/Linux), AUR und
  `latest.json` für den Updater — kein Container-Image.
- **ql700-printserver und Kleinanzeigen-Scraper:** keine Images; systemd auf
  dem Print-Pi bzw. lokales Docker Compose.

Die Images erscheinen im Reiter **Packages** der Organisation:

| Package | Quelle | Tags | Auslöser |
|---|---|---|---|
| `ghcr.io/fixplay-orga/fixplay-public-api` | `fixplay-backend` | `v*`, `latest` | Tag `v*` |
| `ghcr.io/fixplay-orga/fixplay-admin-api` | `fixplay-backend` | `v*`, `latest` | Tag `v*` |
| `ghcr.io/fixplay-orga/fixplay-frontend` | `fixplay-frontend` | `web-v*`, `latest` | Tag `web-v*` |
| `ghcr.io/fixplay-orga/fixplay-frontend-admin` | `fixplay-frontend-admin` | `web-v*`, `latest` | Tag `web-v*` |
| `ghcr.io/fixplay-orga/fixplay-frontend-partners` | `fixplay-frontend-partners` | `web-v*`, `latest` | Tag `web-v*` |
| `ghcr.io/fixplay-orga/fixplay-backup` | `fixplay-backup` | `v*`, `latest`, `main`, `sha-*` | Push auf `main` und Tag `v*` |

Die Workflows leiten den Namensraum aus `${{ github.repository_owner }}` ab —
neue Pakete landen also ohne weitere Änderung in der Organisation. Bereits
vorhandene Images aus der Zeit vor dem Umzug behalten ihren alten Namespace,
bis sie neu getaggt oder in den Einstellungen des Packages übertragen werden.

## Deployment mit Coolify

Produktiv laufen die Dienste auf einem **Coolify**-Server. Coolify zieht die
fertig gebauten Images aus GHCR und startet sie mit den Runtime-Variablen der
jeweiligen Resource — auf dem Zielhost wird **nichts gebaut**. Einen
SSH- oder Compose-Deploy aus der CI gibt es nicht mehr.

- **Ablauf:** Tag pushen → GitHub Actions testet, baut und pusht das Image →
  Coolify zieht den neuen Tag und startet den Container neu.
- **Auto-Deploy (optional):** Ist im Repository das Secret `COOLIFY_WEBHOOK`
  (und bei geschützter API zusätzlich `COOLIFY_TOKEN`) gesetzt, löst der
  Release-Workflow den Redeploy über die Coolify-API aus. Ohne diese Secrets
  endet der Job grün; der Deploy bleibt dann manuell (Tag in Coolify setzen
  und „Redeploy“ drücken).
- **Private Images:** Die GHCR-Pakete sind privat. Der Coolify-Server braucht
  einmalig einen classic PAT mit `read:packages` und einen
  `docker login ghcr.io` (Details in den `docs/COOLIFY.md` bzw.
  `docs/DEPLOYMENT.md` der Repositories).
- **Konfiguration:** ausschließlich über Umgebungsvariablen der
  Coolify-Resource. Ein Image ist für alle Umgebungen identisch; Änderungen an
  Werten brauchen nur einen Redeploy, kein neues Release.
- **Rollback:** älteren `v*`- bzw. `web-v*`-Tag in Coolify setzen und neu
  deployen. Die historischen Tags bleiben in GHCR erhalten.
- **Netz:** fixplay.de (inklusive Public API unter `fixplay.de/api`) und das
  Partner-Portal unter `partners.fixplay-intranet.de` sind öffentlich;
  Admin-Dashboard, Admin-API, der Etikettendrucker und interne Bereiche
  liegen hinter dem WireGuard-VPN.

## Arbeitsweise

- **Contract-first:** Das Nuxt-Frontend bezieht den OpenAPI-Contract als
  Release-Asset des Backends und pinnt Version und SHA256 in
  `packages/api-contract/contract.json`. Die CI prüft den Contract gegen das
  Backend-Release und auf Breaking Changes; Admin- und Partner-Frontend pflegen
  ihre Typdefinitionen selbst.
- **Getrennte Oberflächen:** Kunden-, Admin- und Partner-Portal haben eigene
  APIs, Auth-Verfahren und Deployments. Interne Bereiche sind nie öffentlich
  verlinkt; fehlende Rechte führen bewusst auf 404 statt 403.
- **Testbar ohne Hardware und ohne Fremdsysteme:** Rust-Hardwarezugriffe laufen
  hinter Traits mit Mocks, Go-Tests nutzen `testify/mock`, die Frontends
  Vitest, MSW und Docker-Rezepte für reproduzierbare Builds.
- **Deutsch als Produktsprache**, Code, Kommentare und Commits auf Englisch —
  mit deutschen Fachbegriffen dort, wo sie eindeutiger sind.
- **Release über Tags, nicht über Handarbeit:** Container-Images entstehen aus
  Tags (`v*` für Backend und Backup, `web-v*` für die Web-Frontends); die
  Admin-APK wird bei jedem Push auf `master` als `v1.0.N` veröffentlicht, das
  diagnoseTool über `v*`-Tags (GitHub Releases und AUR). Default-Branch ist
  `main` (in Admin, QL-700 und Legacy: `master`); ausgeliefert wird über die
  daraus gebauten Images und Releases.

## Sicherheit

Bitte Schwachstellen nicht als öffentliches Issue melden. Nutze
**Security → Report a vulnerability** im betroffenen Repository oder wende dich
vertraulich an den Repository-Owner. Details stehen in
[`SECURITY.md`](../SECURITY.md). Zugangsdaten und API-Keys liegen ausschließlich
in GitHub Secrets bzw. `.env`-Dateien und werden nie committet.
