# CLAUDE.md – samt-x-workspace

Instruksjoner for Claude Code på tvers av alle repoer i GitHub-organisasjonen `samt-x`.
Denne filen lastes også når Claude startes fra en undermappe (f.eks. `samt-bu-docs/`),
i tillegg til det aktuelle repoets egen `CLAUDE.md`.

## Hva er dette?

Et workspace-repo som ligger i roten av `S:\app-data\github\samt-x-repos\`.
Under-repoene er **selvstendige git-repoer** klonet som undermapper, og er ignorert
av dette repoets `.gitignore` (whitelist). Commit aldri innhold fra under-repoene her.

Prosjektet er **SAMT-BU** (Sammenhengende tjenester for barn og unge). Hovedkanalen
er dokumentasjonsnettstedet `https://docs.samt-bu.no/` (Hugo, Cloudflare Pages),
bygget fra `samt-bu-docs` med flere innholdsrepoer montert som Hugo-moduler.

## Repoer

Kartlagt 2026-09-30 fra README-er, `hugo.toml` og innhold. Sjekk mot kilden ved tvil.

Alle repoene har **topics** (fra 2026-10-31): `project-samt-bu`, `scope-project` eller `scope-shared` (levetid), og type
(`content`, `tasks`, `models` …). Regelen står i Konvensjoner i `solution-task-management` (#31). Nytt repo → topics.
Prefikset `samt-bu-` bare for prosjektspesifikke repoer. Repoer som skal leve videre (`scope-shared`) får typen som prefiks:
`solution-`, `content-` (fra 2026-11-12, `solution-task-management#51`). `team-architecture` og `team-semantics` er eldre navn og står urørt.
Innhold og oppgaver for arkitektur, semantikk og juss ligger med vilje i hvert sitt repo.

### Nettstedet docs.samt-bu.no

`samt-bu-docs` er hovedrepoet. Det har egen `CLAUDE.md`, som du skal lese ved arbeid der.
Fra 2026-11-15 (solution-samt-bu-docs#82) er det **plattform og redaksjonell ramme**; innhold med egen ansvarlig flyttes til
moduler. Write i `samt-bu-docs`: `samt-bu-core-team`, `samt-bu-editorial` (Redaksjon, Cat og Erik), `content-bots` og testkontoen
`erikhag1test`. `samt-bu-alle` har bare Read der (fra 2026-11-15), og Write på modulene Behov og Innsikt. Temaet finner repoet for en side selv (`page-repo.html`), så en ny modul krever ingen temaendring.
Innholdsrepoene under er **Hugo-moduler** (`go.mod` + `content/`): `samt-bu-docs` henter
dem via `[[module.imports]]` i `hugo.toml` og monterer `content/` på stien som står i tabellen.
Modulstiene skrives `github.com/SAMT-X/...` med store bokstaver.

| Repo | Montert på (under `content/`) | Innhold |
|---|---|---|
| `samt-bu-docs` | – (eget innhold) | Nettstedet: `hugo.toml`, egne seksjoner (behov, innsikt, prosjektstyring, om …), Cloudflare-oppsett |
| `hugo-theme-samt-bu` | – | Tema (Docdock/Altinn-basert). **Git-submodule** i `samt-bu-docs/themes/`, ikke Hugo-modul. README er fortsatt Altinns. |
| `team-architecture` | `arkitektur/overordnet-arkitektur` | Overordnet arkitektur, arkitekturstyring |
| `team-semantics` | `arkitektur/informasjonsarkitektur` | Informasjonsarkitektur (domenemodell, kartlegging). Write for teamene `samt-bu-information-models` og `samt-bu-architecture` og kjerneteamet. Teamet `samt-bu-semantics` ble slått inn i `samt-bu-information-models` 2026-10-31 (`team-semantics#1`). |
| `samt-bu-pilot-1` … `-6` | `pilotering/pilot-1` … `-6` | Én modul per pilot (brukerreiser, arkitektur, juss …). Pilot 5 (Id-er i utdanning, Sikt) og Pilot 6 (Foreldres tilgang til data) opprettet 2026-10-10, spor i `samt-bu-common-tasks#70`. Har også pilotens **oppgaver som issues**, ett repo til ett pilotprosjekt (se `samt-bu-common-tasks` under). |
| `samt-bu-pilot-7` | `pilotering/pilot-7` | Pilot 7 «Digital dialog mellom barnehage/skole og hjemmet» (case 11), opprettet 2026-10-28 og montert 2026-10-29. Pilotleder Christiane Fröhlich (`ChristianeFrhlich`). Brett: Project 19, seks issues = arbeidspakkene. Porteføljekort `samt-bu-portfolio#12`. «Om pilot 7» bygger på planutkastet v0.1. |
| `samt-bu-pilot-10` | `pilotering/pilot-10` | Pilot 10 «MVP for dataområde» (kortnavn Dataområde, KS), opprettet 2026-11-29 som første delprosjekt med programmene i `solution-task-management/.github/scripts/delprosjekt/` (`opprett.py`, `rettigheter.py`, spesifikasjon `delprosjekter/pilot-10.toml`, solution-task-management#56). Brett: Project 22. Porteføljekort `samt-bu-portfolio#14`. Pilotleder Andreas A. Grønbekk (`agronbekk`, invitert 2026-12-02), eier i spesifikasjonen og Owner på porteføljekortet. Team `samt-bu-pilot-10` (Erik også maintainer). «Om pilot 10» venter på tekst fra planen i Teams. |
| `content-legal` | `arkitektur/juss` | Juss, varig innhold (`scope-shared`), delprosjekt på linje med overordnet arkitektur og informasjonsarkitektur. Lå under `prosjektleveranser/rammeverk/juss` den første dagen (alias). Opprettet 2026-11-12 (`solution-task-management#51`); den lokale siden Juss i `samt-bu-docs` er flyttet hit med samme id. Første repo med prefikset `content-`. Oppgavene ligger i `samt-bu-legal`. Siden «Oppgaver og framdrift» viser tidslinjen for Project 21. |
| `samt-bu-governance` | `styring` | Styring: arbeidsmodell, beslutningslogg, deltakere og tilgang, oppgaver og oppfølging, samlinger. Flyttet fra lokal `content/prosjektstyring/` i `samt-bu-docs` 2026-11-15 med historikk (`git filter-branch`), ny adresse `/styring/`, gamle adresser i `_redirects` (solution-samt-bu-docs#82). Eier: kjerneteamet. Ingen issues eller brett. |
| `samt-bu-needs` | `behov` | Behov: de 31 casene (use cases) og andre behov. Flyttet fra lokal `content/behov/` i `samt-bu-docs` 2026-11-15 med historikk (233 commits), **samme adresse**. Write for `samt-bu-alle`. Sidekommentarene på case 24 (tidligere `samt-bu-docs` #97/#98) er overført hit som #1/#2 (solution-samt-bu-docs#82). |
| `content-insight` | `innsikt` | Felles innsikt: EU og data spaces, FoU, medieoppslag, begrepsapparat. Varig (`scope-shared`). Flyttet fra lokal `content/innsikt/` i `samt-bu-docs` 2026-11-15 med historikk (72 commits), **samme adresse**. Write for `samt-bu-alle` (solution-samt-bu-docs#82). |
| `samt-bu-drafts` | `utkast` | Utkast og forslag (use cases, piloter, temaer) |
| `samt-bu-market-engagement` | `ekstern-markedsdialog` | Ekstern markedsdialog |
| `solution-samt-bu-docs` | `prosjektleveranser/loesninger/samhandlingsplattform/samt-bu-docs` | Dokumentasjon av selve docs-plattformen (brukerveiledning, teknisk, veikart) |
| `solution-task-management` | `prosjektleveranser/loesninger/samhandlingsplattform/oppgavestyring` | Oppgavestyring som egen løsning (repo↔Project, konvensjoner, API-fallgruver), opprettet 2026-10-10. Har også **issues for oppgavestyringen**, blant annet de tidligere `samt-bu-architecture` nr. 28 og 32 (nå #1 og #2). Brett: Project 18 «SAMT-BU Task management» (fra 2026-10-27, `solution-task-management#19`). `solution-samt-bu-docs` har Project 17 «SAMT-BU Docs platform»; milepælene der er veikartkategorier. Kategorien «Samhandlingsplattform» (med siden Introduksjon, som også dekker valget av git-plattform) er lokal i `samt-bu-docs`. Den erstattet «CMS-løsninger» og «Styringsløsninger» 2026-10-11. |

Innholdsmodulene får automatiske commits («Auto: oppdater lastmod i frontmatter [skip ci]»),
så du bør pulle før du endrer noe.

### Øvrige repoer

| Repo | Innhold |
|---|---|
| `samt-bu-files` | Dokumentarkiv (Word/PDF): `drafts/`, `contributions/`, `library/`, `project-files/`. Offentlig repo. Office-filer lenkes via Office Online-mønsteret i brukerens globale CLAUDE.md. |
| `samt-bu-common-tasks` | **Felles oppgaver** på tvers av pilotene, som GitHub Issues; repoet har bare README. Het `Oppgaver` til 2026-10-10 (gamle adresser sendes videre). Overgangen til ett repo per pilot er gjennomført, med spor i #69: Pilot 1, 2 og 3 er flyttet til `samt-bu-pilot-1` (Project 1), `samt-bu-pilot-2` (Project 2) og `samt-bu-pilot-3` (Project 4), og Pilot 4 til `samt-bu-pilot-4` (Project 3). Unntak: to sidekommentarer fra docs-nettstedet står i Project 3. De må ligge i sidens repo for at kommentarpanelet skal finne dem, og ble derfor overført fra `samt-bu-docs` (#97/#98) til `samt-bu-needs` (#1/#2) 2026-11-15. Pilot 5 og 6 har Project 9 og 10. Merk: Project 3 = Pilot 4 og Project 4 = Pilot 3. |
| `information-models` | Kjerstis arbeidsrepo for semantikk: 30 issues (prosjektarbeid), brett Project 6 «SAMT-BU Informasjonsmodeller», og en skisse av personmodellen som OWL/SHACL (`models/person/`, 2026-03-27). Write: teamet `samt-bu-information-models`. Navn og plassering av modellfilene venter på avtale med Kjersti (`solution-task-management#31`). |
| `samt-bu-archi-models` | ArchiMate-modeller og målbilder, med Python-skript for generering og reparasjon. **Privat arbeidsmateriale, ikke i docs.** `samt-bu-alle` har Read (fra 2026-10-23), så prosjektdeltakerne kan lese den. Skrivetilgang via teamet `samt-bu-archimate` (Morten, Cat, Erik), som også har Write på `kode-archiscripts`. Klones **ikke** her, se merknad under. |
| `kode-archiscripts` | jArchi-skriptbibliotek (ca. 280 `.ajs`-skript, kjerne i `common/`). Flyttet fra `nasjonal-arkitektur` 2026-08-17. |
| `samt-bu-intern-admin` | Internt arbeidsmateriale og administrasjon for kjerneteamet (medlemsoversikt m.m.). **Privat:** bare `samt-bu-core-team` og eierne, fordi grunnrettigheten for orgen er «No permission» fra 2026-10-23 (`solution-samt-bu-docs#72`). Het `samt-bu-intern` til 2026-10-23. |
| `samt-x.github.io` | Enkel landingsside for orgen. Lenker til den gamle adressen `samt-bu.github.io/samt-bu-docs/`, ikke `docs.samt-bu.no`, så den er trolig utdatert. |
| `samt-bu-architecture` | Oppgaverepo for generisk arkitektur og sluttleveransen (rammeverk for datasentrisk tjenesteutvikling), holdt adskilt fra pilotenes oppgaver. Bare **GitHub Issues**, ingen commits, så `pull-all` gir feilmelding her til første commit. Oversikt i Project 5 «SAMT-BU rammeverk og generisk arkitektur». Issues starter på #13: Kjerstis første oppsett (`#1`–`#12` og Project 8 «Arkitektur») ble slettet 2026-10-05 etter avtale, med spor i #31. Issue-konvensjon foreslått i #32. |
| `samt-bu-legal` | Oppgaverepo for juss på tvers av pilotene (2026-11-12, `solution-task-management#51`), brett Project 21 «SAMT-BU Legal». Team `samt-bu-legal` (Erik, Benedicte `benedicteos` som team maintainer, så hun kan legge til medlemmer), Maintain på `samt-bu-legal` og `content-legal`. Pilotenes egne juridiske oppgaver ligger i pilotrepoene. Porteføljekort `samt-bu-portfolio#13` (Owner `benedicteos`). |
| `solution-task-management-examples` | **Eksempler, ikke oppgaver** (2026-11-01, `solution-task-management#40`): issuene A–G på Project 20 «[EXAMPLE] Timeline», brukt på docs-siden Tidslinje. Datoene flyttes hver uke av `example-dates.py` (i Timeline-workflowen) etter `example-dates.json` i `solution-task-management`. Står i EXCLUDE i synken til Project 12. Regelen står i Konvensjoner, «Eksempler i dokumentasjonen». Ikke Hugo-modul. |
| `samt-bu-portfolio` | Porteføljekort: ett issue per pilot, produkt og arbeidsområde, på Project 13 «SAMT-BU Overview – Portfolio» (Status = fase, Category, Owner, Health, Target date). Opprettet 2026-10-19 (B1, `solution-task-management#10`). Holdes utenfor samlebrettet Project 12 «SAMT-BU Overview – All tasks», som fylles hver time av Action i `solution-task-management`. |
| `.github` | Felles standardfiler for orgen: **issue-skjemaer**, ett per issue type (Task, Solution proposal, Question, Decision, Risk, Problem – het Bug til 2026-10-26), engelsk typenavn og norsk tekst. Gjelder alle repoer uten egne skjemaer (ingen har det). Opprettet 2026-10-26 (`solution-task-management#17`). **Klonet til `samt-x-dotgithub/`**, fordi løkkene i skriptene (`*/`) hopper over mapper med punktum. Må være offentlig. |
| ~~`demo-repository`~~ | Slettet 2026-10-23. Var GitHubs standard demo-repo fra oppsettet av orgen (Kjersti, 2026-02-06), aldri i bruk. |

**Merknad om `samt-bu-archi-models`:** Den eneste klonen ligger i
`S:\app-data\archi\archi-models\samt-bu-archi-models\`, sammen med de andre Archi-prosjektene.
Ikke klon repoet inn i dette workspacet. En kopi ble laget og slettet igjen 2026-09-30.
`pull-all`/`sync-all` dekker ikke denne klonen, så den må pulles for seg.

## Skript i roten

- `pull-all.sh`, `push-all.sh`, `sync-all.sh` (+ `.bat`-innpakninger) – løkker over alle
  undermapper. Foretrekk `sync-all.sh` for toveis synk; den løser aldri konflikter selv.
- `status-all.sh` (+ `.bat`) – én statuslinje per repo, endrede filer under, endrer ingenting. `--fetch` henter først.
  Laget 2026-10-24 for at Claude skal slippe løkker over stier, som gir stopp for tillatelse.
- `prs-all.sh` – åpne pull requests i **alle** repoene i orgen (GraphQL, også repoer som ikke er klonet): forfatter, dato,
  hvem som er bedt om review. Endrer ingenting. Laget 2026-11-03 (s111).
- `outside-contributors.sh` – kontoer **utenfor orgen** som har bidratt i et offentlig repo (PR, issue, kommentar, review), minus de
  som er krysset av som vurdert i `solution-task-management#50`. Innpakning: skriptet ligger i `solution-task-management/.github/scripts/`,
  og Sync All tasks holder #50 oppdatert hver time. Endrer ingenting lokalt. Laget 2026-11-03 (s113, #49).
- `check-translations.sh` – sider der norsk og engelsk ikke er i takt, i begge retninger (se «Oversettelse» under).
  Innpakning: selve skriptet ligger i `samt-bu-docs/.github/scripts/`, så workflowen `translations.yml` kan kjøre det.
  `--diff` viser endringene som må oversettes, `--repo <navn>` avgrenser. Endrer ingenting. Laget 2026-11-02 (s110).
- `reweight_content.py` – renummererer `weight:` i `_index.*.md` i innholdsmodulene.
  Stiene er hardkodet til `S:/app-data/github/samt-x-repos/...`.

## Sesjonsrutiner

Fra 2026-10-05 startes alle sesjoner fra **denne mappen**, også når arbeidet gjelder
`samt-bu-docs`. Claude Codes minne er knyttet til startmappen, så docs-minnet
(sesjon 1–82, trigger-frasene, alle prosjektnotater) lastes **ikke** automatisk herfra.
Det må leses eksplisitt.

| Minne | Sti | Innhold |
|---|---|---|
| Docs-minnet | `C:\Users\Win11_local\.claude\projects\S--app-data-github-samt-x-repos-samt-bu-docs\memory\` | Nettstedet, Archi, caser, målbilder, sesjonshistorikk |
| Workspace-minnet | `C:\Users\Win11_local\.claude\projects\S--app-data-github-samt-x-repos\memory\` (autolastet) | GitHub-orgen, Projects, arbeid på tvers |
| Backup | `S:\app-data\github\erikhag1git-repos\claude-memory\` (`samt-bu-docs\` og `samt-x-repos\`) | Kopi av begge |

Den detaljerte prosedyren står i docs-minnets `session-start-prompts.md`. Følg den,
med tilpasningene under.

### «Start sesjon»

1. Les `C:\Users\Win11_local\.claude\CLAUDE.md`.
2. Les fra docs-minnet: `MEMORY.md`, `critical-notes.md`, `project_neste-sesjon.md`
   og `session-start-prompts.md`.
3. Les veikartet (`solution-samt-bu-docs/content/veikart/`, alle `_index.nb.md`).
4. Kjør `bash S:/app-data/github/samt-x-repos/status-all.sh --fetch`. Det viser status for **alle** repoene,
   også temaet som submodule.
   Kjør så, uten å spørre, `bash S:/app-data/github/samt-x-repos/pull-all.sh` og
   `bash S:/app-data/github/samt-x-repos/check-translations.sh` (ca. 4 sek). Pull først, ellers ser sjekken ikke endringer andre har
   gjort siden forrige sesjon. Resultatet vises i statusen og brukes i punkt 10.
5. List åpne issues i `solution-samt-bu-docs` (teknisk backlog for docs) og åpne
   oppgaver i Project 5 (`samt-bu-architecture`).
   Kjør `bash S:/app-data/github/samt-x-repos/prs-all.sh` og vis **alle åpne pull requests** i orgen som tabell: repo#N med lenke,
   tittel, forfatter, alder og **hvem som kan behandle**: eieren fra CODEOWNERS, som skriptet viser (alle repoene har den fra
   2026-11-15, tabellen «Hvem behandler pull requests» i Konvensjoner, solution-task-management#46). PR-er åpnet før 15.11 har ingen
   review-forespørsel fra CODEOWNERS. Nytt repo → ny rad i tabellen, så `py -I solution-task-management/.github/scripts/codeowners.py --apply`.
   Kjør også `bash S:/app-data/github/samt-x-repos/outside-contributors.sh` og vis kontoene **til vurdering** (login, første bidrag).
   Er det nye, foreslå å føre dem inn i `samt-bu-intern-admin/medlemmer.md` som «potensiell», og minn om å krysse av i
   [solution-task-management#50](https://github.com/samt-x/solution-task-management/issues/50) når de er vurdert (#49).
   **Påminnelse om medlemslista** (Erik, s113): vis login og merknad for dem i
   [medlemmer.md](https://github.com/samt-x/samt-bu-intern-admin/blob/main/medlemmer.md) (privat, kjerneteamet) med status
   «potensiell», «?» eller «inaktiv», og be Erik vurdere dem (invitere, avklare, fjerne). Les fila lokalt med Grep, ikke `cat`.
   Bare login, status og merknad i chatten, ikke e-post eller telefon.
6. Sjekk at backup er i sync med **begge** minnemappene.
   Sjekk også utløpet for `gh`-tokenen (`gh api -i rate_limit`, headeren `github-authentication-token-expiration`).
   Varsle Erik hvis det er under 30 dager igjen. Er headeren borte, er en token uten utløp i bruk – si fra.
   Sjekk også datoen for tokenene på `samt-x-bot` (fine-grained, i Bitwarden). Utløpet kan ikke leses fra API-et, så
   varsle Erik under 30 dager før datoen her. Ny token: oppdater datoen her.
   - `BUILD_REPORT_TOKEN`: Actions-secret i `samt-bu-docs`, Issues read/write på `solution-samt-bu-docs`. **Utløper 2027-10-25.**
   - `DOCS_REBUILD_TOKEN`: **org-secret** i `samt-x`, delt med de 18 modulrepoene (content-legal fra 2026-11-13, samt-bu-governance, samt-bu-needs og content-insight fra 2026-11-15, samt-bu-pilot-10 fra 2026-12-01), Contents read/write på `samt-bu-docs`.
     **Utløper 2027-10-25.**
   - `WORKER_PAT` (klassisk, `repo`) har **ingen utløpsdato**. Den brukes av Cloudflare-workeren («Foreslå endring») og skal byttes (solution-samt-bu-docs#85).

   Les også de nye linjene i `S:/app-data/claude/logs/permission-prompts.log` (se «Tillatelsesstopp» under).
7. Sjekk innloggingen i Chrome-profilen «Claude», hvis utvidelsen er koblet til: åpne en fane med github.com og en med
   docs.samt-bu.no, og se om Erik er innlogget. Er han ikke det, la fanene stå på innloggingen: `github.com/login`, og på
   docs-siden «Endre» → logg inn (popupen kan havne utenfor fanegruppen). Ta GitHub først, så går docs-innloggingen
   uten passord. Erik skriver passordet selv, aldri Claude. Er utvidelsen ikke koblet til, nevn det kort og gå videre.
8. Bekreft hvilke filer som er lest, og gi en kort status.
9. Avslutt med **Claude-hint** (under), kort og uendret, som påminnelse til Erik.
10. **Oversettelse:** vis resultatet av sjekken fra punkt 4, også når det er 0 («Oversettelse: 0 sider»). Er det treff, vis
    sidene (repo, side, grunn) og spør Erik med AskUserQuestion: «Oversette N sider nå?», med «Ja (Recommended)» først og
    «Nei» som andre valg. Ja → følg «Oversettelse» under. Nei → nevn at de står på
    [solution-samt-bu-docs#91](https://github.com/samt-x/solution-samt-bu-docs/issues/91), og gå videre.

### Claude-hint (vises ved «Start sesjon»)

| Hva | Hvordan |
|---|---|
| Fortsette forrige samtale | `claude --continue` fra denne mappen · velg fra liste: `claude --resume` |
| Bytte modus (auto, plan, …) | **Shift+Tab** – modusen står nederst. `defaultMode` er `auto` |
| Tunge skriptdager | `claude --continue --allowedTools "Bash(python:*)"` (gjelder bare den sesjonen) |
| Svar på tillatelsesspørsmål | Velg **«Yes»**, ikke «don't ask again» – det lagrer en varig regel |
| Kjøre en kommando selv | `! <kommando>` – kjører i **Bash**, ikke PowerShell |
| Gi Claude en mappe til | `/add-dir <sti>` (f.eks. NGI Zero, bare ved behov) |
| Navngi sesjonen | `/rename <navn>` |
| Admin-sesjon i GitHub | Eget vindu: `$env:GH_TOKEN = "<admin fra Bitwarden>"; claude --continue` |
| Nettleser for Claude | Bare Chrome-profilen **«Claude»** (fersken). Logg inn per oppgave, ut etterpå. Ikke koblet? Klikk stjernen → sjekk innlogging i sidepanelet |

### «Avslutt sesjon»

Som i `session-start-prompts.md`, men:

- **Dokumentasjon:** før git, sjekk at hver endring i funksjonalitet i sesjonen har en «Dokumentasjon:»-linje (se Arbeidsregler).
  Mangler det, gjør vurderingen og oppdateringen nå. Er noe gitt nytt navn i sesjonen, kjør søket etter det gamle navnet
  i alle innholdsrepoene (se Arbeidsregler) også her. Avslutningen er kontrollen, ikke stedet dokumentasjonen skrives.
- **Risiko:** sjekk på samme måte at hver endring har en «Risiko: …»-linje (se Arbeidsregler). Mangler den, vurder nå.
- **Oversettelse:** før git, kjør uten å spørre `bash S:/app-data/github/samt-x-repos/pull-all.sh` og
  `bash S:/app-data/github/samt-x-repos/check-translations.sh` (lokalt, så sesjonens egne endringer er med selv om
  [solution-samt-bu-docs#91](https://github.com/samt-x/solution-samt-bu-docs/issues/91) ikke er oppdatert ennå). Vis resultatet,
  også når det er 0. Er det treff, vis sidene og spør Erik med AskUserQuestion: «Oversette N sider før vi avslutter?»,
  med «Ja (Recommended)» først og «Nei» som andre valg. Ja → følg «Oversettelse» under. Nei → nevn at de står på #91.
- **Git:** commit og push i hvert berørte repo, også workspace-repoet.
- **Issues i riktig repo:** docs-plattformen → `solution-samt-bu-docs`, oppgavestyringen → `solution-task-management`, generisk arkitektur →
  `samt-bu-architecture`, piloter → pilotens eget repo (`samt-bu-pilot-N`), felles pilotoppgaver → `samt-bu-common-tasks`. Lukk alltid med en sluttkommentar om
  resultatet. **Sluttkommentaren skal ha linjen «Dokumentasjon: …»** (se Arbeidsregler). **Før lukking:** kryss av
  gjenstående-lister i tidligere kommentarer (`- [ ]` → `- [x]` med kort merknad om hvor det ble gjort, eller flyttet
  til nytt issue). Sjekk: `gh api repos/<org>/<repo>/issues/<N>/comments --paginate --jq '.[].body' | grep -c -F -- '- [ ]'` skal gi 0
  (ikke tekst i anførselstegn inni jq, det stopper Bash-vakten). Administrative endringer i repo/Projects får et `chore`-issue som spor, i det
  repoet endringen gjelder (f.eks. `samt-bu-architecture#31`, `samt-bu-common-tasks#69`).
- **Minne:** docs-spesifikt i docs-minnet, GitHub-org og arbeid på tvers i workspace-minnet.
  Sesjonshistorikken (`project_sesjonshistorikk.md` i docs-minnet) er felles og har én nummerering.
- **Backup:** hooken `sync-memory.ps1` (PostToolUse, Write|Edit) kopierer begge minnemappene til `claude-memory` og committer
  og pusher selv («Memory-oppdatering <tid>»), for workspace-minnet fra s121. Ved avslutning: sjekk bare at `claude-memory` er
  ren og i takt (`git -C … status -sb`). Endringer gjort med Bash eller andre verktøy fanges ikke av hooken – kopier dem for hånd.
- **Sesjonslogg:** `save-session-log.py` finner nyeste samtale uansett startmappe og virker herfra.
- **Skjermbilder:** kopier bildene Erik har limt inn fra sesjonens midlertidige mappe
  (`%TEMP%\claude\<prosjektmappe>\<sesjons-id>\images\`, stien står i bildemeldingene) til
  `S:\app-data\claude\session-images\s<N>\`, med samme nummer som sesjonsloggen. Temp-mappen kan tømmes av
  Windows, og Claude Code sletter samtalefilene (`.jsonl`) etter 30 dager. Bildene legges **ikke** i `claude-memory`,
  fordi de kan vise innstillinger. Ved prematur avslutning: kopier på nytt ved ekte slutt (overskriver).
- **Utlogging i Chrome-profilen «Claude»:** Minn Erik på det, og tilby å gjøre det selv: først docs.samt-bu.no (avataren →
  «Logg ut», sletter bare tokenen lokalt), så github.com (avataren → «Sign out» → bekreft). Spør med AskUserQuestion, ett ja/nei-spørsmål per sted, og logg bare ut der Erik svarer ja. Er utvidelsen ikke koblet
  til, eller er profilen ikke brukt i sesjonen, holder det med påminnelsen. Begrunnelse: en innlogget nettleser har alle
  rettighetene til kontoen, mens `gh`-tokenen er strammet inn (sesjon 92).
- **Tillatelsesstopp:** les sesjonens linjer i `permission-prompts.log` og foreslå nye regler til Bash-vakten (se under).
- **Navn på sesjonen** (fra s110): Velg selv et kort navn som sier hva som er gjort (f.eks. `s92 Tilganger og org-opprydding`),
  uten å spørre Erik, **først** i prosedyren. Skriv det med Write til `S:/app-data/claude/session-titles/<sesjons-id>.txt`
  (sesjons-id-en er mappenavnet i scratchpad-stien). Hooken `session-title.js` setter da navnet, med samme virkning som `/rename`,
  ved Eriks neste melding eller når sesjonen gjenopptas. Claude kan ikke kjøre `/rename` selv. Bruk navnet i sesjonshistorikken.
  **Helt til slutt**, etter alt annet (omlagt etter Eriks ønske, s113): skriv rett ut «Sesjonen har fått navnet «<navn>».», og spør
  med AskUserQuestion «Vil du beholde navnet?» med tre valg: «Behold (Recommended)», «Endre» (Erik skriver det nye navnet i «Other»)
  og «Diskuter» (Claude foreslår to–tre alternativer, eller Erik sier hva som skurrer). Nytt navn → skriv det i fila og rett
  sesjonshistorikken. Har Erik allerede gitt sesjonen et navn med `/rename`, bruk det.
  **Etter svaret, som siste setning:** «Navnet vises i `/resume` når du sender neste melding, eller neste gang sesjonen åpnes.»
  Grunnen: svar på AskUserQuestion er ikke en melding, så hooken kjører ikke av dem (s111 fikk ikke navnet av den grunn). Testes:
  hooken også på PostToolUse for AskUserQuestion, så ekstra melding ikke trengs (neste-sesjon-lista, s113). Finnes ikke
  `C:/Users/Win11_local/.claude/hooks/session-title.js`, vis linjen `/rename <navn>` i en kodeblokk øverst i sluttmeldingen, som før.

### Oversettelse

Fra 2026-11-03 (s110): Claude Code oversetter sidene som står på
[solution-samt-bu-docs#91](https://github.com/samt-x/solution-samt-bu-docs/issues/91). Lista holdes oppdatert av workflowen
`translations.yml` i `samt-bu-docs`. Reglene står på docs-siden
[Oversettelse](https://docs.samt-bu.no/prosjektleveranser/loesninger/samhandlingsplattform/samt-bu-docs/teknisk-dokumentasjon/oversettelse/)
(`solution-samt-bu-docs/content/teknisk-dokumentasjon/oversettelse/`). Følg dem. Kort:

1. Pull de berørte repoene. Kjør `check-translations.sh --diff` for å se hva som er endret.
2. Oversett fra den fila som er endret sist, i begge retninger. `id` uendret, `weight`/`aliases` som originalen, `status` på målspråket,
   `/en/` på interne lenker, `ui=en-US`/`nb-NO` på Office-lenker. Store sider kan gå til subagenter (som i s110).
3. Commit med linjen `Oversatt-fra: nb` (eller `en`) i meldingen. Ellers ser originalen utdatert ut ved neste sjekk.
4. Push, og kjør `check-translations.sh` på nytt. Er et treff falskt, legg det i `samt-bu-docs/.github/translation-ignore.txt`
   med grunnen.
5. Feil i originalen (avkuttet tekst, feil lenke) rettes ikke i stillhet. Meld dem til Erik.

### Tillatelsesstopp

Hooks i `~/.claude/hooks/` (Erik installerer, mappen er sperret for Claude):

- `bash-guard.js` (PreToolUse) avviser Bash-kommandoer som ville gitt et tillatelsesspørsmål. Reglene står i workspace-minnet
  `feedback_faste-stier-i-kommandoer.md`, avvisningene i `S:/app-data/claude/logs/bash-guard.log`.
- `log-permission.js` (PermissionRequest, fra 2026-10-27) skriver hvert spørsmål Erik faktisk får til
  `S:/app-data/claude/logs/permission-prompts.log`: tid, sesjon, modus, verktøy og kommando. Grunnen i dialogen og Eriks svar
  er ikke med, fordi Claude Code ikke gir hooks de opplysningene.
- `session-title.js` (UserPromptSubmit og SessionStart, fra s110) gir sesjonen navnet Claude har skrevet i
  `S:/app-data/claude/session-titles/<sesjons-id>.txt` (se «Navn på sesjonen» under «Avslutt sesjon»). Uten fil gjør den ingenting.

Ny type stopp i loggen: lag ny regel i en kopi av vakten i scratchpad, legg en testlinje i `S:/app-data/claude/test-bash-guard.js`,
kjør testen mot kopien, og la Erik kopiere den på plass med `! cp`. Stopp som er riktige (f.eks. `rm -rf`, sletting via API) skal stå.

## Arbeidsregler

- Git-kommandoer mot et under-repo: bruk `git -C <repo> ...`, ikke `cd`.
- Endringer i flere repoer: commit og push hvert repo separat.
- Språk: innhold og commit-meldinger på norsk (bokmål), med mindre repoet bruker engelsk.
- **Dokumentasjon følger endringen** (regel fra Erik, 2026-10-25). Hver endring i funksjonalitet skal vurderes mot
  dokumentasjonen, enten den løser et issue eller ikke. Det gjelder tema, CI, skript, workflows, Projects og oppsett i orgen.
  Vurder og oppdater i samme økt, før arbeidet meldes ferdig:
  1. **Løsningsdokumentasjonen**: teknisk dokumentasjon i `solution-samt-bu-docs` eller `solution-task-management`.
  2. **Brukerveiledningen**: hva brukeren ser og gjør (`solution-samt-bu-docs/content/brukerveiledning/`).
  3. **Annet**: `CLAUDE.md`-filer, veikart, README, minne.

  **Når:** fortløpende, ikke samlet til «Avslutt sesjon». «Ferdig» betyr at endringen er **i bruk** (live), ikke hvert
  mellomsteg. Mens en utforming diskuteres med Erik, venter dokumentasjonen. Den skrives når endringen er tatt i bruk
  (presisert av Erik 2026-10-26, s100).
  **Navnebytte** (type, felt, side, repo, merkelapp …): søk etter det gamle navnet i `content/` i **alle** innholdsrepoene,
  ikke bare der det er kjent at det står. Ett Grep per repo: en glob over flere repoer kan gi null treff uten å ha søkt
  (s100: slik ble «Rapporter feil» i `solution-samt-bu-docs` funnet).

  Nettstedet oppdateres **på norsk og engelsk** (`_index.nb.md` og `_index.en.md`).
  Kontrollen skal **skrives ned**, ikke bare tenkes. Sluttkommentaren på issuet, eller meldingen til Erik når det ikke er et
  issue, har linjen `Dokumentasjon: <hva som er oppdatert, med lenke>` eller `Dokumentasjon: ikke berørt, fordi <grunn>`.
  Uten den linjen er arbeidet ikke ferdig. Ved «Avslutt sesjon»: gå gjennom sesjonens endringer og sjekk at hver har en slik linje.
- **Risiko vurderes ved hver endring** (regel fra Erik, 2026-11-02, `solution-task-management#43`). Samme sted og tid som
  dokumentasjonslinjen: sluttkommentaren, eller meldingen til Erik, har også linjen `Risiko: opprettet/oppdatert <repo#N> (<hva>)`
  eller `Risiko: ikke berørt, fordi <grunn>`. Vurder om endringen skaper, endrer eller fjerner en risiko, også i eksisterende
  Risk-issues og når en risiko påvirker en annen (koble dem under Relationships). Nytt Risk-issue bare ved en reell konsekvens,
  ellers holder «ikke berørt, fordi …». Søk etter eksisterende først. Gjelder Claude; for prosjektdeltakerne avgjøres det i #43.
