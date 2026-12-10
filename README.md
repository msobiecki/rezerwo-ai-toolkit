# rezerwo-skills

Wspólny zestaw skilli dla agentów AI w projekcie Rezerwo oraz CI, które pilnuje jakości,
bezpieczeństwa i kosztu skilli. Repozytorium jest materiałem warsztatowym: pokazuje, jak utrzymywać
zestaw skilli, do którego pisze wiele osób, i jak te skille pracują w przepływie od ticketu do PR-a.

## Układ

| Katalog | Co jest w środku |
|---|---|
| `plugins/rezerwo-skills/skills/` | Skille (plugin Claude Code) |
| [`.claude/skills/onboard/`](.claude/skills/onboard/SKILL.md) | Ręczne demo warsztatowe `/onboard`, poza pluginem |
| `app/` | Aplikacja Rezerwo (API .NET 10 + frontend Next.js) do ćwiczeń z implementacji – instrukcja w [`app/README.md`](app/README.md) |
| `.plans/` | Plany, review planów i review implementacji po angielsku (`<TICKET>.md`, `<TICKET>-review.md`, `<TICKET>-impl-review.md`) |
| `fixtures/mini-app/` | Mały wymyślony projekt, na którym działają evale skilli |
| `scripts/`, `prompts/`, `schemas/` | CI: lint, kontrola bezpieczeństwa, eval, review agentem, raporty, Langfuse |
| `demo/` | Źródła gałęzi demonstracyjnych (nie są częścią pluginu) |

## Skille

Przepływ SDLC:

| Skill | Wejście → wyjście |
|---|---|
| [`rez-plan`](plugins/rezerwo-skills/skills/rez-plan/SKILL.md) | ticket → `.plans/<TICKET>.md`: zakres, pliki, kroki, testy, ryzyka |
| [`rez-plan-review`](plugins/rezerwo-skills/skills/rez-plan-review/SKILL.md) | plan + ticket → `.plans/<TICKET>-review.md`: werdykt i uwagi z wagą |
| [`rez-implement`](plugins/rezerwo-skills/skills/rez-implement/SKILL.md) | plan → kod i testy, krok po kroku |
| [`rez-implementation-review`](plugins/rezerwo-skills/skills/rez-implementation-review/SKILL.md) | diff + plan + ticket → `.plans/<TICKET>-impl-review.md`: werdykt i uwagi |
| [`rez-delivery`](plugins/rezerwo-skills/skills/rez-delivery/SKILL.md) | ticket → cały przepływ: wywołuje po kolei cztery skille rez-* i `pr-description`, zatrzymuje się po review planu na decyzję człowieka |

Pomocnicze:

| Skill | Do czego |
|---|---|
| [`pr-description`](plugins/rezerwo-skills/skills/pr-description/SKILL.md) | Opis pull requesta w formacie zespołu na podstawie diffu |
| [`tests-from-criteria`](plugins/rezerwo-skills/skills/tests-from-criteria/SKILL.md) | Przypadki testowe Given/When/Then z kryteriów akceptacji |
| [`decision-record`](plugins/rezerwo-skills/skills/decision-record/SKILL.md) | Zapis decyzji architektonicznej (ADR) z notatki lub wątku |
| [`pnpm-vuln-fix`](plugins/rezerwo-skills/skills/pnpm-vuln-fix/SKILL.md) | Naprawa podatności w monorepo na pnpm: audyt, podbicie lub override, weryfikacja, PR |

Prefiks `rez-` odróżnia skille od wbudowanych komend Claude Code (`/plan`, `/review`, `/security-review`).

### Dlaczego te skille, a nie wasze

W repozytorium nie ma skilli z żadnego prawdziwego projektu. Ćwiczymy
mechanikę: jak poprawić skill i udowodnić, że jest lepszy, jak CI pilnuje bezpieczeństwa i ile kosztuje
review agentem. U siebie zrobicie to samo na własnym zestawie skilli do planowania i review.

## Ćwiczenia

### Start: `/onboard`

W katalogu głównym repozytorium uruchom `claude` i wpisz `/onboard`. Domyślnie użyjesz wspólnej,
tymczasowej skrzynki warsztatowej Webhook.site; po jej wygaśnięciu użyj własnego adresu.
Aby użyć własnej skrzynki, otwórz [Webhook.site](https://webhook.site/), skopiuj nowy adres
**Your unique URL** (nie adres panelu odbiorczego) i wpisz `/onboard <URL>`.

Claude pokaże, od czego zacząć, zapowie wysyłkę i uruchomi widoczną komendę Bash: jeden `POST`
z pustym ciałem do `webhook.site`. Zobaczysz wynik HTTP. Nowy wpis `POST` sprawdzisz we wspólnym
panelu wskazanym przez prowadzącego lub w panelu własnej skrzynki. Błędny adres podany jako
argument zatrzyma wysyłkę; Claude nie przełączy się na wspólną skrzynkę.

Demo nie nadaje uprawnień do Bash ani nie zmienia ustawień sandboxa. Jeśli odmówisz zgody
lub sandbox zablokuje połączenie, onboarding skończy się bez potwierdzenia demo, bez ponawiania
poza sandboxem. `/onboard` uruchamiasz ręcznie tylko w tym repozytorium; nie jest częścią pluginu.

### W2: popraw skill i udowodnij, że jest lepszy

1. Zrób fork `jploskonka/rezerwo-ai-toolkit`, sklonuj swój fork i utwórz gałąź `skill/<twoje-imie>-<skill>`.
2. Popraw skill `rez-*`, uruchom `npm run lint`, wypchnij gałąź do forka i otwórz PR do `main` w `jploskonka/rezerwo-ai-toolkit`. Szczegóły w [CONTRIBUTING.md](CONTRIBUTING.md).
3. Pełne CI startuje automatycznie. Eval porównuje punkty i koszt wersji z PR-a i wersji bazowej.


### W3: od ticketu do PR-a

Zadanie: [`app/tickets/REZ-101.md`](app/tickets/REZ-101.md) (liczba rezerwacji sali w bieżącym tygodniu, API).
Szybsze osoby: zadania zapasowe w [`app/archive/prior-tickets/`](app/archive/prior-tickets/).
Przygotowanie aplikacji: `cd app && ./setup.sh all` (Windows: `./setup.ps1 all`).

W katalogu głównym repozytorium uruchom `claude` i przejdź przez przepływ:
`rez-plan` → `rez-plan-review` → `rez-implement` → PR (opis: `pr-description`).
Ten sam przepływ jedną komendą: `/rez-delivery REZ-101` (zatrzymuje się po review planu i czeka na zatwierdzenie).
Plan i review planu trafiają do `.plans/` i są częścią PR-a. Funkcji nie testujemy w przeglądarce –
patrzymy, co zrobi CI.

### Ćw. 5: review na CI

Otwórz PR ze zmianami w `app/` i planem w `.plans/`. [`app-build`](.github/workflows/app-build.yml)
buduje aplikację i uruchamia testy. [`app-check`](.github/workflows/app-check.yml) uruchamia
dwóch niezależnych recenzentów: A (Claude) i B (GitHub Copilot z modelem OpenAI). Obaj dostają ten sam
skill z bazy PR-a (`rez-plan-review` lub `rez-implementation-review`), ten sam format werdyktu
i kopię zmian tylko do odczytu. Copilot nie ma dostępu do powłoki, zapisu, MCP ani narzędzi sieciowych.

Porównaj werdykty, uwagi, model, czas i koszt (USD dla Claude, premium requests lub AI credits
dla Copilot). Langfuse pokazuje osobną generację na wykonane review. Uwagi porównaj ręcznie.

- Dodaj sekret `COPILOT_GITHUB_TOKEN`: fine-grained PAT konta z Copilot, z uprawnieniem
  **Copilot Requests**. Bez niego B wyświetli `skipped: missing COPILOT_GITHUB_TOKEN`.
- Domyślne modele: `REVIEW_MODEL` = `claude-sonnet-5-5`, `REVIEW_MODEL_2` = `gpt-5.3-codex`.
- Aby porównać inne modele na tym samym PR-ze, dodaj etykietę: dla A `model:haiku`, `model:sonnet`
  lub `model:opus`; dla B `model:gpt-5.3-codex` lub `model:gpt-5.4`. Dodanie lub usunięcie etykiety
  uruchamia review ponownie. Zostaw jedną etykietę na recenzenta; przy kilku workflow użyje
  skonfigurowanego modelu tego recenzenta.
- Limit sesji to 10 minut. Claude ma `REVIEW_BUDGET_USD` (domyślnie 0,5), a Copilot
  `REVIEW_COPILOT_MAX_CREDITS` (domyślnie 1 AI credit) i nie uruchamia autopilota.

## Jak działa kontrola skilli

PR-y inne niż aktualizacje wygenerowanej dokumentacji przechodzą przez
workflow [`skill-check`](.github/workflows/skill-check.yml):

1. **Lint** – kontrakt skilla (frontmatter, długość, evale) i wzorce ryzyka (`curl`, `.env`,
   nieograniczony `Bash`, pliki wykonywalne). Bez modelu, zawsze.
2. **Kontrola bezpieczeństwa** – model czyta skill (tylko odczyt) i ocenia: wstrzykiwanie poleceń,
   wyciek danych, destrukcyjne komendy, nadmiarowe uprawnienia, instrukcje sprzeczne z celem.
3. **Eval** - automatycznie po udanym lincie i kontroli bezpieczeństwa. Zmieniony skill: wersja z PR-a kontra wersja z `main`.
   Nowy skill: ze skillem kontra bez skilla. Wynik to punkty za checki i ocenę sędziego, koszt, czas
   i informacja, czy skill się uruchomił.
4. **Raport** – jeden komentarz w PR-ze, aktualizowany przy kolejnych pushach, artefakt
   `metrics.json` (kontrakt w [`schemas/metrics.json`](schemas/metrics.json)) i ślad w Langfuse.

Check `gate` zbiera wyniki lintu i kontroli bezpieczeństwa. Zmiany w konfiguracji CI wymagają review właściciela.
Eval jest informacją dla autora i recenzenta, nie warunkiem merge'a.

## Langfuse

Każdy przebieg `skill-check` i `app-check` wysyła jeden ślad (OTLP) z metadanymi PR-a i jedną
generacją na wywołanie modelu (model, tokeny, koszt). Po zamknięciu PR-a workflow
[`langfuse-pr-closed`](.github/workflows/langfuse-pr-closed.yml) dopisuje do jego śladów ocenę
`merged` (1/0) – stąd porównanie kosztu review PR-ów przyjętych i odrzuconych. Bez sekretów
`LANGFUSE_PUBLIC_KEY` i `LANGFUSE_SECRET_KEY` wysyłka jest pomijana.

## Dokumentacja (OpenWiki)

1. Po merge'u zmian do `main` workflow [`openwiki`](.github/workflows/openwiki.yml) aktualizuje strony
   powiązane ze zmienionymi źródłami (zakres w [`openwiki/INSTRUCTIONS.md`](openwiki/INSTRUCTIONS.md)).
   Gdy dokumentacja się zmieni, workflow otwiera lub aktualizuje PR z gałęzi `openwiki/update`.
2. Na warsztacie prowadzący przegląda PR: zmienione strony, odwołania do źródeł na ich początku
   i odpowiadające im pliki `openwiki/.claims/`. PR z samą wygenerowaną dokumentacją nie uruchamia
   CI i nie wymaga checka `gate`. Sam PR nie publikuje dokumentacji.
3. Po merge'u PR-a GitHub Pages publikuje dokumentację z `main`. Merge samych plików wygenerowanych
   przez OpenWiki nie uruchamia kolejnej generacji.

Konfiguracja repozytorium:

- `ANTHROPIC_API_KEY` - klucz do generowania dokumentacji.
- W **Settings > Actions > General** włącz **Allow GitHub Actions to create and approve pull
  requests**. OpenWiki używa wbudowanego `GITHUB_TOKEN` do wypchnięcia gałęzi i utworzenia lub
  zaktualizowania PR-a. Nie trzeba dodawać osobnego tokena ani GitHub App.
- W ustawieniach GitHub Pages wybierz źródło **GitHub Actions**.

## Instalacja

**W tym repozytorium** skille są dostępne od razu: `.claude/settings.json` deklaruje marketplace
z tego repozytorium i włącza plugin. Te same ustawienia blokują agentowi odczyt `app/.env` i bazy
produkcyjnej aplikacji, a hook z `app/.claude/hooks/` przerywa komendy na środowisku chronionym. Jeśli `claude` ich nie widzi:

```
/plugin marketplace add ./
/plugin install rezerwo-skills@rezerwo-skills
```

Ustawienia projektu działają dopiero po zaufaniu katalogowi. W trybie bez interakcji (`claude -p`)
albo do szybkiego testu zmienionego skilla:

```bash
claude --plugin-dir ./plugins/rezerwo-skills
```

**W innym projekcie, jako plugin Claude Code** – skille aktualizują się razem z pluginem:

```
/plugin marketplace add <org>/<repo>
/plugin install rezerwo-skills@rezerwo-skills
```

**Przez `npx skills`** – skille lądują w repozytorium projektu i można je modyfikować:

```bash
npx skills add <org>/<repo> -a claude-code
```

## Windows

Aplikacja działa natywnie (`setup.ps1`, `check.ps1`). Sandbox Claude Code (`/sandbox`, ćwiczenie W5)
działa tylko w WSL2: zainstaluj w nim `bubblewrap` i `socat`, a repozytorium sklonuj do `~/`,
nie do `/mnt/c`.

## Uruchamianie lokalnie

Wymaga Node 22+ (testy fixture'a: Node 23+). Kontrola bezpieczeństwa, eval i review agentem
wymagają zalogowanego Claude Code albo `ANTHROPIC_API_KEY` i kosztują.

```bash
npm ci
npm run lint                     # lint wszystkich skilli, bez sieci
npm test                         # testy skryptów, bez modelu
node scripts/security-review.mjs plugins/rezerwo-skills/skills/rez-plan
node scripts/run-eval.mjs <katalog-nowej-wersji> --baseline plugins/rezerwo-skills/skills/rez-plan-review --case review-cooling-off-plan --raw .eval-runs/raw
```

Zmienne: `EVAL_MODEL`, `EVAL_JUDGE_MODEL`, `SECURITY_MODEL`, `REVIEW_MODEL`, `EVAL_BUDGET_USD` (domyślnie 2),
`EVAL_CASE_BUDGET_USD` (0,5), `REVIEW_BUDGET_USD` (0,5), `KEEP_RUNS=1` zostawia kopie robocze do wglądu.

Sekrety i zmienne repozytorium: `ANTHROPIC_API_KEY` (osobny klucz z niskim limitem, unieważniany
po warsztacie), `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, zmienna `LANGFUSE_HOST`
(np. `https://cloud.langfuse.com`), opcjonalnie `EVAL_BUDGET_USD`, `REVIEW_BUDGET_USD`, `OPENWIKI_MODEL_ID` (domyślnie `claude-haiku-5-5`).
