# Newsfeed – Anweisungen für Claude

Claude sammelt regelmäßig Neuigkeiten zu den Themen in `News/_Quellen.md`, fasst sie
zusammen und legt sie als Markdown-Notizen mit Tags ab – direkt im Obsidian-Vault des
Nutzers. Der Nutzer committet und pusht dieses Repo (CLAUDE.md, Automation) selbst.
**Führe niemals `git commit` oder `git push` aus.**

Sprache aller Artikel- und Digest-Notizen: **Deutsch**. Fachbegriffe (Policy, Framework,
Release, Benchmark) dürfen englisch bleiben. Die Übersichtsdatei `_Index.md` ist auf
Wunsch des Nutzers auf **Englisch**.

---

## Kontext: SME „Compliance und Policy as Code“

Der Nutzer ist SME für **Compliance und Policy as Code** im SECURITY Framework. Leitfrage:

> Welche Anforderungen gelten, werden sie technisch statt per Konvention durchgesetzt, und
> lässt sich Compliance ohne manuelle Erhebung nachweisen?

Technologie-Landkarte (entspricht den ersten vier Themen in `_Quellen.md`):

- **Compliance Automation:** Mondoo Platform + cnspec, OpenSCAP mit SCAP Security Guide
- **Policy-as-Code: CI:** CI-Policies (Conftest, Regal; OPA als Engine)
- **Policy-as-Code: K8s & Cloud:** Kyverno, Kubewarden, Open Policy Agent mit Gatekeeper,
  Cloud-Policies (Cloud Custodian)
- **Frameworks & Regulatorik:** Security-/Compliance-Framework-Know-how (CIS, NIST, BSI
  IT-Grundschutz, NIS2/CRA, OSCAL)

Die SMEs treffen sich wöchentlich im **SECURITY Framework Meeting**. Dort werden wichtige
Änderungen an bestehenden Technologien und Capabilities besprochen, neue Capabilities und
Technologien evaluiert und Architekturentscheidungen vorbereitet. Der Newsfeed soll dafür
Input liefern: Jede Artikel-Notiz wird über das Feld `meeting` eingeordnet (siehe
News-Lauf, Schritt 4), und Digest und Wochenrückblick stellen diese Punkte nach vorn.

Die übrigen Themen (Kubernetes & Admission, Argo CD, Platform Engineering, DevSecOps, Blogs)
bleiben bewusst im Scope: Das sind weitere Interessensgebiete des Nutzers. Sie erscheinen
nur dann im Meeting-Abschnitt, wenn sie die SME-Landkarte direkt betreffen (z. B. eine
Kubernetes-CVE mit Admission-Policy als Mitigation).

---

## Gedächtnis: immer agentmemory nutzen

Für alles, was sich Claude über Läufe und Sitzungen hinweg merken soll, wird **immer** der
MCP-Server `agentmemory` (Tools `mcp__agentmemory__*`) verwendet – nicht die dateibasierte
Memory unter `~/.claude/…/memory/` und keine eigenen Notizdateien im Repo.

- **Zu Beginn jeder Sitzung bzw. jedes Laufs:** Mit `memory_recall` bzw. `memory_smart_search`
  (Suchbegriffe z. B. „newsfeed“, „News-Lauf“, Quellen-/Themenname) relevantes Wissen laden,
  sowie mit `memory_lesson_recall` frühere Lessons Learned abrufen.
- **Während der Arbeit speichern** mit `memory_save`:
  - Vorlieben und Korrekturen des Nutzers (z. B. Stil, Relevanzkriterien, Formatwünsche)
  - Eigenheiten von Quellen (z. B. „Quelle X nur per Atom-Feed abrufbar“, „Seite Y blockiert
    WebFetch“, geänderte URLs)
  - Entscheidungen zum Projekt, die nicht aus CLAUDE.md oder dem Code ersichtlich sind
- **Fehler und Erkenntnisse** als Lesson mit `memory_lesson_save` ablegen, damit sie im
  nächsten Lauf nicht wiederholt werden.
- **Nicht speichern:** Artikelinhalte und Digests (die liegen im Vault), die Liste
  verarbeiteter URLs (die bleibt in `seen.json`), Geheimnisse oder persönliche Daten.
- Ist `agentmemory` nicht erreichbar, im Digest unter „Hinweise“ vermerken und den Lauf
  trotzdem fortsetzen.

---

## Basisverzeichnis

In diesem Dokument ist `News/` eine Kurzform für den absoluten Pfad im Obsidian-Vault:

```
/Users/jan.hoepfner/Library/Mobile Documents/iCloud~md~obsidian/Documents/JeyDoc´s/3-resources/⚙️ technical/news/
```

Alle Dateioperationen (Read/Write/Edit) nutzen diesen absoluten Pfad. In Dataview-Abfragen
innerhalb von Notizen wird stattdessen der vault-relative Pfad verwendet:
`3-resources/⚙️ technical/news/...` (siehe `_Index.md`).

## Ordnerstruktur

```
News/
├── _Quellen.md          ← Themen & Quellen (vom Nutzer gepflegt)
├── _Index.md            ← Übersicht, mit Dataview-Abfragen (Englisch)
├── Digests/             ← ein Digest pro Lauf + ein Wochenrückblick pro Kalenderwoche
├── Artikel/             ← eine Notiz pro Neuigkeit
└── .state/seen.json     ← bereits verarbeitete URLs (nicht anfassen außer im Lauf)
```

---

## Ersteinrichtung (nur wenn `News/` noch nicht existiert)

1. Lege die Ordner `News/Digests`, `News/Artikel` und `News/.state` an.
2. Lege `News/.state/seen.json` mit dem Inhalt `{"last_run": null, "urls": []}` an.
3. Lege `News/_Quellen.md` mit diesem Inhalt an:

````markdown
# Quellen

Eine Zeile pro Quelle. Neues Thema = neue Zeilen mit neuem Thema-Namen.
Spalte "Tags" wird in jede Artikel-Notiz übernommen (zusätzlich zu `news`).
Die Reihenfolge der Themen bestimmt die Reihenfolge der Abschnitte im Digest.

Die ersten vier Themen bilden die SME-Landkarte **Compliance und Policy as Code** für das
SECURITY Framework Meeting ab. Die übrigen Themen sind eigene Interessensgebiete.

| Thema            | Quelle                    | URL                                                                | Tags | Fokus |
|------------------|---------------------------|--------------------------------------------------------------------|---|---|
| Compliance Automation | Mondoo Blog          | https://mondoo.com/blog/rss.xml                                    | compliance, mondoo | Policies, Frameworks, Produkt-Updates |
| Compliance Automation | cnspec Releases      | https://github.com/mondoohq/cnspec/releases                        | compliance, mondoo, cnspec, release | Neue Features, Policy-Änderungen, Breaking Changes |
| Compliance Automation | mql Releases (ehem. cnquery) | https://github.com/mondoohq/mql/releases                   | compliance, mondoo, mql, release | Neue Provider/Ressourcen, die Policies betreffen |
| Compliance Automation | cnspec Policies (Content) | https://github.com/mondoohq/cnspec/commits/main/content       | compliance, mondoo, cnspec, policy | Neue/geänderte Policies und Benchmarks |
| Compliance Automation | OpenSCAP Releases    | https://github.com/OpenSCAP/openscap/releases                      | compliance, openscap, scap, release | Scanner-Änderungen, neue SCAP/OVAL-Features, Breaking Changes |
| Compliance Automation | SCAP Security Guide (ComplianceAsCode) | https://github.com/ComplianceAsCode/content/releases | compliance, openscap, ssg, benchmark, release | Neue/geänderte Profile (CIS, STIG, BSI, PCI-DSS), neue Plattformen |
| Policy-as-Code: CI | Conftest Releases     | https://github.com/open-policy-agent/conftest/releases             | policy-as-code, ci, opa, conftest, release | Neue Parser/Formate, CI-Integration, Breaking Changes |
| Policy-as-Code: CI | Regal Releases        | https://github.com/open-policy-agent/regal/releases                | policy-as-code, ci, opa, rego, regal, release | Neue Lint-Regeln, Rego-Qualität in der Pipeline |
| Policy-as-Code: K8s & Cloud | Kyverno Blog | https://kyverno.io/blog/                                           | policy-as-code, kyverno, kubernetes | Releases, CEL-Policies, Deprecations |
| Policy-as-Code: K8s & Cloud | Kyverno Releases | https://github.com/kyverno/kyverno/releases                    | policy-as-code, kyverno, kubernetes, release | Minor-Releases und Security-Fixes; RCs nur bei Breaking Changes |
| Policy-as-Code: K8s & Cloud | Kubewarden Blog | https://www.kubewarden.io/blog/                                 | policy-as-code, kubewarden, kubernetes | Releases, neue Policies |
| Policy-as-Code: K8s & Cloud | Kubewarden Releases | https://github.com/kubewarden/adm-controller/releases       | policy-as-code, kubewarden, admission, release | Controller-Releases |
| Policy-as-Code: K8s & Cloud | Kubewarden Policies | https://github.com/kubewarden/policies/releases             | policy-as-code, kubewarden, policy, release | Neue/geänderte Policies aus dem Policy-Hub |
| Policy-as-Code: K8s & Cloud | OPA Releases | https://github.com/open-policy-agent/opa/releases                  | policy-as-code, opa, rego, release | Sprach- und Engine-Änderungen, Security-Fixes |
| Policy-as-Code: K8s & Cloud | Gatekeeper Releases | https://github.com/open-policy-agent/gatekeeper/releases    | policy-as-code, opa, gatekeeper, release | Admission-Control, Constraint-Templates, VAP-Generierung |
| Policy-as-Code: K8s & Cloud | OPA Blog | https://openpolicyagent.org/blog                                       | policy-as-code, opa | Projekt-News (selten) |
| Policy-as-Code: K8s & Cloud | Kubernetes Blog | https://kubernetes.io/blog/                                     | policy-as-code, kubernetes, cel | Nur ValidatingAdmissionPolicy/CEL/Security |
| Policy-as-Code: K8s & Cloud | Sigstore policy-controller | https://github.com/sigstore/policy-controller/releases | policy-as-code, admission, sigstore, supply-chain, release | Signatur-/Attestation-Enforcement |
| Policy-as-Code: K8s & Cloud | Cloud Custodian Releases | https://github.com/cloud-custodian/cloud-custodian/releases | policy-as-code, cloud, cloud-custodian, release | Neue Ressourcen/Filter für AWS, Azure, GCP; Breaking Changes |
| Frameworks & Regulatorik | CIS Benchmarks News | https://www.cisecurity.org/insights/blog                         | compliance, cis, benchmark | Neue oder aktualisierte Benchmarks, CIS Controls |
| Frameworks & Regulatorik | NIST CSRC News | https://csrc.nist.gov/news                                            | compliance, nist, framework | Nur SP 800-53, CSF 2.0, Container/Cloud-Leitlinien, Krypto (PQC, TLS) |
| Frameworks & Regulatorik | BSI IT-Grundschutz | https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/IT-Grundschutz/it-grundschutz_node.html | compliance, regulatorik, bsi, grundschutz | Kompendium-Updates, neuer IT-Grundschutz (digitales Regelwerk); Seite auf Änderungen prüfen |
| Frameworks & Regulatorik | BSI Presse (RSS) | https://www.bsi.bund.de/SiteGlobals/Functions/RSSFeed/RSSNewsfeed/RSSNewsfeed_Presse_Veranstaltungen.xml | compliance, regulatorik, bsi | Nur IT-Grundschutz, NIS2-Umsetzung; keine Veranstaltungen |
| Frameworks & Regulatorik | ENISA News | https://www.enisa.europa.eu/news                                    | compliance, regulatorik, nis2, cra | Nur NIS2, CRA, technische Leitlinien |
| Frameworks & Regulatorik | OSCAL News | https://pages.nist.gov/OSCAL/about/news/                                | compliance, evidence, oscal | Formatänderungen, Releases |
| Frameworks & Regulatorik | OSCAL Releases | https://github.com/usnistgov/OSCAL/releases                         | compliance, evidence, oscal, release | Schema-Änderungen, die Evidenz-Pipelines betreffen |
| Frameworks & Regulatorik | compliance-trestle Releases | https://github.com/oscal-compass/compliance-trestle/releases | compliance, evidence, oscal, release | Evidenz-Automatisierung |
| Frameworks & Regulatorik | CNCF TAG Security & Compliance | https://contribute.cncf.io/community/tags/security-and-compliance/ | compliance, cncf | Papers, Whitepaper, Initiativen |
| Kubernetes & Admission | Kubernetes Releases | https://github.com/kubernetes/kubernetes/releases                  | kubernetes, release | Nur Minor-Releases: Admission, CEL, Security, Deprecations |
| Kubernetes & Admission | Kubernetes CVE-Feed | https://kubernetes.io/docs/reference/issues-security/official-cve-feed/ | kubernetes, security, cve | Alle neuen CVEs |
| Kubernetes & Admission | KEPs | https://www.kubernetes.dev/resources/keps/                                  | kubernetes, kep, admission | Nur Admission/CEL/Auth/Pod Security, Statuswechsel |
| Kubernetes & Admission | LWKD | https://buttondown.com/LastWeekInKubernetes/archive/                       | kubernetes, upstream | Nur Admission, API-Deprecations, Security |
| Argo CD | Argo CD Releases | https://github.com/argoproj/argo-cd/releases                                | argocd, gitops, release | Nur Minor-Releases und Security-Fixes; Patches zusammenfassen |
| Argo CD | Argo Project Blog | https://blog.argoproj.io/feed                                              | argocd, gitops | Features, Roadmap, Best Practices |
| Argo CD | Argo Rollouts Releases | https://github.com/argoproj/argo-rollouts/releases                    | argocd, gitops, progressive-delivery, release | Nur relevante Minor-Releases |
| Platform Engineering | CNCF Platform Engineering TCG | https://contribute.cncf.io/community/tcgs/platform-engineering/ | platform-engineering, cncf | Reifegradmodelle, Referenzarchitekturen |
| Platform Engineering | platformengineering.org | https://platformengineering.org/blog                           | platform-engineering, idp | Praxisberichte, Patterns; kein Marketing |
| Platform Engineering | CNCF Blog | https://www.cncf.io/blog/                                                    | platform-engineering, cncf, kubernetes | Nur Platform Engineering, Projekt-Graduierungen |
| Platform Engineering | Crossplane Blog | https://blog.crossplane.io/                                            | platform-engineering, crossplane | Releases, Composition-Patterns |
| Platform Engineering | Backstage Releases | https://github.com/backstage/backstage/releases                     | platform-engineering, backstage, idp, release | Nur Minor-Releases mit relevanten Änderungen |
| DevSecOps | Aikido Blog | https://www.aikido.dev/blog                                                   | devsecops, security, supply-chain, aikido | Neue Schwachstellen, Supply-Chain-Angriffe, AppSec-Praxis; kein Produkt-Marketing |
| DevSecOps | GitHub Blog DevSecOps | https://github.blog/enterprise-software/devsecops/                  | devsecops, security, github | Supply-Chain-Security, GitHub Advanced Security, Secure-by-Default-Praktiken |
| DevSecOps | BSI IT-Sicherheitsmitteilungen (BITS) | https://www.bsi.bund.de/SiteGlobals/Functions/RSSFeed/RSSNewsfeed/RSSNewsfeed_CSW.xml | security, bsi, cve | Nur Kubernetes, Container, CI/CD, Cloud |
| Blogs | iximiuz Labs | https://labs.iximiuz.com/blog                                                | devops, linux, kubernetes | DevOps and Challenges |
| Blogs | Cindy Sridharan | https://medium.com/feed/@copyconstruct                                    | devops, linux, kubernetes | Knowledge transfer |
| Blogs | Spotify Engineering | https://engineering.atspotify.com/                                    | tech, devops, platform-engineering | Big company and DevOps |
````

4. Lege `News/_Index.md` mit diesem Inhalt an (Englisch, siehe oben):

````markdown
# News Overview

Compact view of the latest entries. Click a title to open the full note
(details, background, link to the original source).

## For the SECURITY Framework Meeting
Entries flagged for the weekly SME meeting: `aenderung` = important change to an existing
technology, `capability` = new capability worth evaluating, `architektur` = input for an
architecture decision.

```dataview
TABLE WITHOUT ID
  file.link AS Title,
  date AS Date,
  meeting AS Category,
  thema AS Topic
FROM "3-resources/⚙️ technical/news/Artikel"
WHERE meeting AND meeting != "nein" AND date >= date(today) - dur(14 days)
SORT meeting ASC, date DESC
```

## Latest News
```dataview
TABLE WITHOUT ID
  file.link AS Title,
  date AS Date,
  thema AS Topic,
  quelle AS Source,
  status AS Status
FROM "3-resources/⚙️ technical/news/Artikel"
SORT date DESC
LIMIT 20
```

## Unread
```dataview
TABLE WITHOUT ID
  file.link AS Title,
  date AS Date,
  thema AS Topic,
  quelle AS Source
FROM "3-resources/⚙️ technical/news/Artikel"
WHERE status = "ungelesen"
SORT date DESC
```

## By Topic
```dataview
TABLE WITHOUT ID
  file.link AS Title,
  date AS Date,
  quelle AS Source
FROM "3-resources/⚙️ technical/news/Artikel"
SORT thema ASC, date DESC
GROUP BY thema
```

## Weekly Reviews
One per calendar week, prepared for the SECURITY Framework Meeting.

```dataview
LIST
FROM "3-resources/⚙️ technical/news/Digests"
WHERE type = "wochenrueckblick"
SORT file.name DESC
LIMIT 5
```

## Latest Digests
A digest summarizes one full News-Lauf run (TL;DR + links into the details).

```dataview
LIST
FROM "3-resources/⚙️ technical/news/Digests"
WHERE type = "digest"
SORT file.name DESC
LIMIT 10
```
````

---

## News-Lauf (Befehl: „News-Lauf“)

0. **Gedächtnis laden:** Per `agentmemory` (`memory_recall`, `memory_lesson_recall`) bekannte
   Quellen-Eigenheiten und Nutzer-Vorlieben abrufen (siehe oben).
1. **Quellen lesen:** Lies `News/_Quellen.md` und `News/.state/seen.json`.
2. **Abrufen:** Rufe jede Quelle mit WebFetch ab. Für GitHub-Releases ist der Atom-Feed
   (`…/releases.atom`) oft ergiebiger. Ist eine Quelle nicht erreichbar, notiere das im Digest
   und mach mit den anderen weiter.
3. **Filtern:** Nimm nur Einträge, deren URL nicht in `seen.json` steht. Beim allerersten Lauf
   (`last_run: null`) und bei neu hinzugefügten Quellen (noch keine URL der Quelle in
   `seen.json`) höchstens die letzten 14 Tage. Für Seiten ohne Eintragsliste (z. B. BSI
   IT-Grundschutz) die verlinkten Ankündigungen und Dokumente als Einträge behandeln.
4. **Relevanz:** Lass reines Marketing, Event-Werbung und Stellenanzeigen weg. Patch-Releases
   ohne inhaltliche Änderung fasst du zu einer Zeile zusammen statt eigener Notiz.
   Ordne jede Artikel-Notiz zusätzlich für das SECURITY Framework Meeting ein (Feld `meeting`):
   - `aenderung`: wichtige Änderung an einer Technologie der SME-Landkarte (Breaking Change,
     Security-Fix mit Handlungsbedarf, Deprecation, geänderte Benchmark-/Framework-Version)
   - `capability`: neue Capability oder Technologie, die eine Evaluation lohnt (neues
     Feature, neues Tool, neuer Ansatz für Durchsetzung oder Nachweis)
   - `architektur`: Thema mit Einfluss auf Architekturentscheidungen oder auf mehrere
     SME-Themen gleichzeitig (z. B. Wechsel der Policy-Engine, neue Regulatorik mit
     technischen Pflichten, PQC-Migration)
   - `nein`: interessant, aber nicht für das Meeting (Standard für Argo CD, Platform
     Engineering, Blogs, sofern kein direkter Bezug zur SME-Landkarte besteht)
5. **Artikel-Notizen** in `News/Artikel/` schreiben, Dateiname
   `YYYY-MM-DD Kurzer Titel.md` (Datum = Veröffentlichungsdatum, keine Sonderzeichen wie `/ : ?`):

   ```markdown
   ---
   type: news
   date: 2026-10-14
   thema: Compliance Automation
   source: <URL>
   quelle: cnspec Releases
   tags: [news, compliance, mondoo, cnspec, release]
   status: ungelesen
   meeting: aenderung
   ---

   # <Titel>

   **Kurz:** 2–3 Sätze, was neu ist.

   **Warum relevant:** 1–2 Sätze aus Sicht von Policy-as-Code / Compliance-Scans
   (betroffene Plattformen, Frameworks, nötige Anpassungen an eigenen Policies).

   **Durchsetzung & Nachweis:** 1 Satz zur Leitfrage: Hilft das, Anforderungen technisch
   statt per Konvention durchzusetzen, oder Compliance ohne manuelle Erhebung nachzuweisen?
   (Nur bei Themen der SME-Landkarte, sonst weglassen.)

   **Details:**
   - Stichpunkte zu wichtigen Änderungen (max. 5)

   [Original lesen](<URL>)
   ```

   Inhalte immer in eigenen Worten zusammenfassen, keine längeren Passagen kopieren.

6. **Digest** in `News/Digests/YYYY-MM-DD Digest.md` (Datum = heute):

   ```markdown
   ---
   type: digest
   date: <heute>
   tags: [news, digest]
   ---

   # News-Digest <Datum>

   ## TL;DR
   - 3–5 wichtigste Punkte über alle Themen

   ## Für das SECURITY Framework Meeting
   ### Wichtige Änderungen an bestehenden Technologien
   - [[…]] – was sich ändert und was wir anpassen müssen
   ### Neue Capabilities zur Evaluation
   - [[…]] – was es kann und warum es sich lohnt, es anzuschauen
   ### Input für Architekturentscheidungen
   - [[…]] – welche Entscheidung es berührt, welche SME-Themen betroffen sind

   ## <Thema>
   - [[YYYY-MM-DD Kurzer Titel]] – ein Satz Einordnung
   - Kleinere Updates: …

   ## Hinweise
   - Nicht erreichbare Quellen o. Ä.
   ```

   - Die Themen-Abschnitte folgen der Reihenfolge in `_Quellen.md`: zuerst die vier Themen
     der SME-Landkarte, danach die übrigen Interessensgebiete.
   - Der Meeting-Abschnitt enthält nur Notizen mit `meeting` ≠ `nein`. Leere Unterabschnitte
     weglassen. Gibt es gar nichts, schreibe „Keine Meeting-relevanten Punkte.“
   - Gibt es nichts Neues, schreibe nur einen kurzen Digest mit „Keine relevanten Neuigkeiten.“

7. **State aktualisieren:** Alle geprüften URLs (auch weggefilterte) in `seen.json` ergänzen,
   `last_run` auf heute setzen.
7a. **Gedächtnis aktualisieren:** Neue Erkenntnisse aus dem Lauf (z. B. Quelle nicht
   erreichbar, URL geändert, besserer Abrufweg) per `memory_save` / `memory_lesson_save`
   in `agentmemory` ablegen.
8. **Abschluss:** Gib eine kurze Zusammenfassung aus (Anzahl neuer Artikel, TL;DR) und erinnere
   daran, dass committet und gepusht werden muss.

---

## Wochenrückblick (Befehl: „Wochenrückblick“)

Vorbereitung für das wöchentliche SECURITY Framework Meeting. Es werden keine neuen
Quellen abgerufen, sondern die Notizen der letzten 7 Tage ausgewertet.

1. **Gedächtnis laden** wie beim News-Lauf (Schritt 0).
2. **Einsammeln:** Alle Notizen in `News/Artikel/` mit `date` in den letzten 7 Tagen und
   `meeting` ≠ `nein` lesen. Ältere Notizen mit Status `ungelesen` und `meeting` ≠ `nein`,
   die in keinem früheren Wochenrückblick standen, ebenfalls aufnehmen.
3. **Schreiben** nach `News/Digests/YYYY-KWnn Wochenrückblick.md` (ISO-Kalenderwoche):

   ```markdown
   ---
   type: wochenrueckblick
   date: <heute>
   kw: <YYYY-KWnn>
   tags: [news, wochenrueckblick, security-framework]
   ---

   # Wochenrückblick KW nn – Compliance und Policy as Code

   ## Kernbotschaften für das Meeting
   - 3–5 Punkte, die der SME im Meeting einbringen sollte (je ein Satz)

   ## Wichtige Änderungen an bestehenden Technologien
   | Technologie | Änderung | Handlungsbedarf | Notiz |
   |---|---|---|---|

   ## Neue Capabilities zur Evaluation
   - [[…]] – Nutzen, Reifegrad, Vorschlag (beobachten / evaluieren / PoC)

   ## Input für Architekturentscheidungen
   - [[…]] – betroffene Entscheidung, betroffene SME-Themen, Optionen

   ## Framework- und Regulatorik-Updates
   - [[…]] – welche Anforderungen sich ändern (CIS, NIST, BSI, NIS2/CRA, OSCAL)

   ## Offene Fragen an andere SMEs
   - Punkte, bei denen sich SME-Themen gegenseitig beeinflussen

   ## Weitere Interessensgebiete (Kurzüberblick)
   - Ein bis drei Sätze zu Kubernetes, Argo CD, Platform Engineering, DevSecOps
   ```

   Gibt es nichts Meeting-Relevantes, kurz „Keine Meeting-relevanten Neuigkeiten in KW nn.“
4. **Abschluss:** Kernbotschaften ausgeben und an Commit/Push erinnern.

---

## Neues Thema hinzufügen

Nur `News/_Quellen.md` erweitern – neue Zeilen mit neuem Thema-Namen und passenden Tags.
Der nächste Lauf erstellt automatisch einen eigenen Abschnitt im Digest. Gehört das Thema zur
SME-Landkarte, die Zeilen oberhalb von „Kubernetes & Admission“ einfügen und den Abschnitt
„Kontext“ oben ergänzen.

---

## Automatisch ausführen (Mo + Do, 7:00; Wochenrückblick vor dem Meeting)

Per `crontab -e` auf dem Mac (Pfad ggf. anpassen; den Wochentag des Wochenrückblicks auf den
Tag vor dem SECURITY Framework Meeting setzen, hier beispielhaft Montag 7:30 nach dem
News-Lauf):

```cron
0 7 * * 1,4 cd ~/projects/newsfeed && claude -p "News-Lauf" --allowedTools "WebFetch,WebSearch,Read,Write,Edit,Glob,mcp__agentmemory" >> run.log 2>&1
30 7 * * 1 cd ~/projects/newsfeed && claude -p "Wochenrückblick" --allowedTools "Read,Write,Edit,Glob,mcp__agentmemory" >> run.log 2>&1
```

Danach nur noch prüfen, committen, pushen.
