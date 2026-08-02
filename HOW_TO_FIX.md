# Fix dla build = SKIP oraz CMake errors

## Problem 1: Build pokazuje jako `skip` / `Build Aseprite in 0s`

### Objawy
- W GitHub Actions widzisz:
  - `Check latest Aseprite release` ✅ 4s
  - `Build Aseprite` ⏭️ 0s (skipped)
- Na liście runów: success, ale bez binarki
- Ostatni run `30764147269` na master dokładnie tak wyglądał.

### Root cause
Stary workflow ma taki warunek w jobie `check-version`:

```yaml
- name: Should we start new build?
  id: should_build
  if: github.event_name == 'workflow_dispatch' || github.ref == 'refs/heads/fix' || steps.version_check.outputs.cache-hit != 'true'
  run: echo "should_build=true" >> $GITHUB_OUTPUT
```

Co to oznacza:
- Jeśli `cache-hit == true` (wersja już zbudowana) **i** event to `push` na `master` **i** nie jest to `workflow_dispatch` ani `fix` branch → step `should_build` w ogóle się nie wykonuje → output `should_build` jest pusty → warunek `if: needs.check-version.outputs.should_build == 'true'` w jobie `build-aseprite` jest fałszywy → GitHub pokazuje **SKIP**.

To celowe dla `schedule` (codzienne sprawdzanie czy jest nowa wersja Aseprite), ale mylące dla `push`. Dodatkowo branch `arena/*` nie był w ogóle na liście `on.push.branches`, więc push na ten branch nie triggerował workflow w ogóle.

### Fix w `WORKFLOW_FIX/aseprite_build_deploy.yml` (teraz zaaplikowany)

1. **Push zawsze buduje** - naprawia "skip" na push do master:
```yaml
- name: Should we start new build?
  id: should_build
  if: always()   # zawsze uruchom, nawet jeśli cache-hit
  run: |
    SHOULD_BUILD="false"
    if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
      SHOULD_BUILD="true"
    elif [ "${{ github.event_name }}" = "push" ]; then
      SHOULD_BUILD="true"   # <-- TO NAPRAWIA SKIP
    elif [ "${{ steps.version_check.outputs.cache-hit }}" != "true" ]; then
      SHOULD_BUILD="true"
    fi
```

2. **Dodano `arena/*` do triggerów**:
```yaml
on:
  push:
    branches:
      - master
      - fix
      - arena/*   # teraz push na arena/019fc410-aseprite-builder triggeruje
```

3. **Dodano `workflow_dispatch` input `force_build`** - możesz wymusić build ręcznie:
```yaml
workflow_dispatch:
  inputs:
    force_build:
      description: 'Force build even if version cached'
      type: boolean
      default: false
```

4. **Dodano `permissions: contents: write`** - potrzebne dla `softprops/action-gh-release`.

5. **Lepsze logowanie**: teraz w logach `check-version` zobaczysz dokładnie:
```
Event: push, Ref: refs/heads/master, cache-hit: true, force_build input: false
-> push event, budujemy
Decyzja końcowa: should_build=true
```

---

## Problem 2: CMake errors `laf/cmake/c_flag_overrides.cmake`

### Objawy
```
include could not find ... laf/cmake/c_flag_overrides.cmake
Your Aseprite repository looks incomplete.
```

### Root cause
- `download_url` empty z powodu rate limit GitHub API (bez tokena)
- `unzip -d aseprite` tworzy zagnieżdżony folder `aseprite/Aseprite-vX-Source/`
- Brak walidacji `laf` przed cmake

### Fix
- Używamy `GITHUB_TOKEN` dla API: `curl -H "Authorization: token $GITHUB_TOKEN"`
- Walidacja URL + fail jeśli pusty
- Robust unzip: szuka `CMakeLists.txt` zagnieżdżonego i przenosi zawartość do `aseprite/`
- Walidacja `laf/cmake/c_flag_overrides.cmake`, fallback do `git clone --recursive` jeśli brakuje
- Versioned Skia cache: `skia-${{ env.SKIA_VERSION }}-${{ matrix.os }}-cache` + restore-keys
- Dodano `actions/checkout@v4`
- Fix OpenSSL/PATH na Windows
- Dodano steps dla Ubuntu/macOS

---

## Jak zaaplikować fix (ważne - uprawnienia `workflows`)

Z powodu ograniczenia GitHub Apps, token z Arena bez uprawnienia `workflows` **nie może pushować** plików w `.github/workflows/` przez `git push`. Dostajesz błąd:

```
refusing to allow a GitHub App to create or update workflow `.github/workflows/aseprite_build_deploy.yml` without `workflows` permission
```

Dlatego w tym repozytorium fix jest w dwóch miejscach:
- `WORKFLOW_FIX/aseprite_build_deploy.yml` - **to jest pushowane bez problemu**
- `.github/workflows/aseprite_build_deploy.yml` - **musisz skopiować ręcznie**

### Opcja A: Ręczne skopiowanie przez GitHub Web UI (zalecane)
1. Na GitHub otwórz `WORKFLOW_FIX/aseprite_build_deploy.yml` w branchu `arena/019fc410-aseprite-builder`
2. Skopiuj całą zawartość
3. Przejdź do `.github/workflows/aseprite_build_deploy.yml` na branchu `master`
4. Kliknij Edit (ikonka ołówka) i wklej zawartość
5. Commit directly to master

Lub lokalnie:
```bash
cp WORKFLOW_FIX/aseprite_build_deploy.yml .github/workflows/aseprite_build_deploy.yml
git add .github/workflows/aseprite_build_deploy.yml
git commit -m "Fix skip build"
git push origin master  # push z Twojego lokalnego git, nie z Arena App
```

### Opcja B: Reconnect GitHub w Arena z `workflows` permission
1. W Arena rozłącz i podłącz ponownie GitHub, zaznaczając uprawnienie `workflows`
2. Wtedy push z Arena będzie mógł nadpisać workflow file

### Opcja C: Użyj tego brancha
W tym branchu `arena/019fc410-aseprite-builder` plik `WORKFLOW_FIX` jest już poprawiony i spushowany. Plik `.github/workflows/aseprite_build_deploy.yml` lokalnie w tym workspace też jest poprawiony (patrz `git status` - pokazuje jako modified). Skopiuj go ręcznie do mastera.

---

## Jak teraz wymusić build

Po zastosowaniu fixa:

1. **Push na master** - zawsze buduje (nie ma już skip):
   ```bash
   git commit --allow-empty -m "Trigger build"
   git push origin master
   ```

2. **Workflow dispatch z force_build**:
   - GitHub → Actions → Build and deploy Aseprite → Run workflow → zaznacz `force_build`

3. **Schedule** nadal działa inteligentnie:
   - Jeśli nowa wersja Aseprite → cache miss → build
   - Jeśli ta sama wersja → cache hit → skip (oszczędza minuty)

---

## Weryfikacja że fix działa

Po pushu powinieneś zobaczyć:
- `Check latest Aseprite release` → log: `Decyzja końcowa: should_build=true`
- `Build Aseprite` → nie 0s tylko 10-20 minut, buduje Skia + Ninja
- Na końcu: draft Release z zipem

Jeśli nadal widzisz `skip`, sprawdź:
- Czy `.github/workflows/aseprite_build_deploy.yml` na masterze ma `if: always()` w kroku `Should we start new build?`
- Czy `on.push.branches` zawiera Twój branch
- Czy w logach `check-version` jest `should_build=true`

Powodzenia!
