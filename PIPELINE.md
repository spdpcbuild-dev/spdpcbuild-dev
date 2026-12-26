# Ogólne wymagania pipeline • spdpcbuild-dev

Od 26 grudnia 2026 zasada obejmuje wszystkie obecne i przyszłe repozytoria konta `spdpcbuild-dev`, wszystkie gałęzie i wszystkie nowe commity wykonywane w imieniu właściciela. Obowiązuje w pracy ręcznej, w ChatGPT / Codex, Claude, automatyzacji wydań, synchronizacji gałęzi i zadaniach CI tworzących zmiany.

## Tożsamość

- GitHub Author i Committer muszą wskazywać konto [spdpcbuild-dev](https://github.com/spdpcbuild-dev) o ID `334140785`. Dotyczy również dokumentacji, zmian wersji, merge commitów i squash.
- W Git używać nazwy `spdpcbuild-dev` i adresu `334140785+spdpcbuild-dev@users.noreply.github.com`. Przy operacjach przez API GitHub może pobrać nazwę wyświetlaną z profilu. O zgodności rozstrzyga powiązanie obu pól z ID konta.
- Nie tworzyć commitów właściciela jako Codex, Claude, bot, konto techniczne lub anonimowy użytkownik. Nie dodawać narzędzi jako współautorów.
- Zachować oryginalne autorstwo cudzych commitów, w tym historii upstream, oraz istniejącą historię. Synchronizacja fast-forward przenosi istniejące commity i nie zmienia ich metadanych.
- Tożsamość wykonującego push sprawdzać niezależnie od metadanych Git. Dla operacji wymagających pushu właściciela użyć uwierzytelnionego połączenia tego konta. Samo ustawienie nazwy i e-maila nie zmienia wykonawcy GitHub Actions. Jeżeli połączenie nie spełnia wymagań, pozostawić zmiany do zatwierdzenia właścicielowi. Nie umieszczać poświadczeń w plikach ani logach.

## Kontrola przed zapisem i po nim

1. Sprawdzić właściwe repozytorium, gałąź i SHA bazowe. Stosować reguły publikacji projektu. Ta zasada nie daje zgody na merge, wdrożenie lub zmianę historii.
2. Dla Git ustawić tożsamość w kontekście danego repozytorium lub zadania i sprawdzić wynik obu poleceń git var. Zmienne środowiskowe oraz lokalne ustawienia mogą nadpisać konfigurację globalną.

```sh
git config --local user.name spdpcbuild-dev
git config --local user.email 334140785+spdpcbuild-dev@users.noreply.github.com
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

3. Przed wysłaniem sprawdzić wszystkie własne nowe commity, w tym automatyczne scalenia. Przy korzystaniu z API najpierw sprawdzić konto połączenia. Przy rozbieżności wstrzymać publikację.
4. Po zapisie odczytać commit za pomocą GitHub API i potwierdzić `author.id == 334140785` oraz `committer.id == 334140785`. Raportować repozytorium, gałąź, SHA i niezgodności. Nie naprawiać opublikowanej historii przez force push bez osobnego uzgodnienia.

## Wdrożenie reguły

Dokument jest wspólną specyfikacją. GitHub nie rozprowadza go automatycznie do klonów, agentów ani runnerów. Przy tworzeniu lub zmianie pipeline podłączyć tę zasadę do instrukcji projektu i zweryfikować każdy krok tworzący commit. Przy pracy na cudzych repozytoriach nie przenosić tej tożsamości bez upoważnienia.
