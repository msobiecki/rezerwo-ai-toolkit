---
name: pnpm-vuln-fix
description: Naprawia podatności zależności w monorepo na pnpm - audyt, podbicie paczek, a gdy się nie da override w pnpm-workspace.yaml, weryfikacja i PR. Używaj, gdy użytkownik prosi o przeanalizowanie lub naprawienie podatności, wynik pnpm audit, "podbij paczki", "przygotuj override", "security fix deps". Nie używaj do zwykłych aktualizacji bez kontekstu bezpieczeństwa ani do PR-ów od Renovate.
---
# Naprawa podatności (pnpm monorepo)

1. Przygotowanie: `git fetch origin`, nowa gałąź `fix/security-vulnerabilities` od domyślnej gałęzi zdalnej,
   `pnpm install --frozen-lockfile`. Zanotuj wersję pnpm z `packageManager`.
2. Audyt: `pnpm audit --json`, potem tabela: paczka, wersja, poprawiona wersja, severity, ścieżka (`pnpm why <pkg> -r`).
3. Dla każdej podatności, w tej kolejności:
   a. podbij bezpośrednią zależność lub wpis w catalogu, jeśli nowsza wersja ją naprawia;
   b. `pnpm update -r --depth Infinity <pkg>`, potem sprawdź lockfile (`grep "^  <pkg>@" pnpm-lock.yaml`), bo bywa, że nic się nie rusza;
   c. override z zakresem w `pnpm-workspace.yaml` (`"<pkg>@<range>": <fixed>`), z komentarzem, skąd przychodzi.
   Nie podnoś major w override bez sprawdzenia API (np. minimatch 10 nie eksportuje `makeRe` tak jak 9).
   Paczki wydawane razem (jedna rodzina, wspólne peer deps) podbijaj razem; jeśli repo ma `minimumReleaseAgeExclude`, dopisz je tam.
4. Przejrzyj istniejące overrides; nieaktualne zgłoś (usuwasz je w osobnym PR, nie w tym).
5. Weryfikacja: `pnpm audit` jeszcze raz, potem skrypty repo (check-types, lint, test, catalog:check, build).
   Jeśli coś padnie, wycofaj tę jedną zmianę i oznacz paczkę jako nienaprawioną.
6. Changeset (patch) tylko dla aplikacji, które się zmieniły. Upewnij się, że formatter nie rusza `.changeset/*.md`.
7. Przed pushem: rebase na domyślną gałąź. W konflikcie lockfile weź jej wersję i zrób `pnpm install`.
8. Commit `fix(deps): ...`, potem `gh pr create`. Opis PR: tabela naprawionych, lista nienaprawionych
   z powodem, wynik weryfikacji.
9. Raport w czacie: link do PR i to, co zostało.

Bez powłoki lub sieci (np. gdy dostajesz tylko wklejony wynik audytu) nie zgaduj wersji z rejestru:
oddaj tabelę z punktu 2 i plan z punktu 3 (bump / update / override dla każdej paczki), a brakujące dane oznacz jako do sprawdzenia.
