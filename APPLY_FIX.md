# Jak zastosować fix na workflow (bo bot nie może pushować workflow bez uprawnień)

1. Otwórz plik WORKFLOW_FIX/aseprite_build_deploy.yml w repo (zawiera poprawkę)
2. Skopiuj całą zawartość (Ctrl+A, Ctrl+C)
3. Otwórz .github/workflows/aseprite_build_deploy.yml -> kliknij ołówek (Edit)
4. Wklej skopiowaną zawartość
5. Commit bezpośrednio do tego brancha `fix-workflow-final-web`

Alternatywnie: na GitHub wejdź w ten PR i kliknij "Files changed" -> edytuj plik .github/workflows/aseprite_build_deploy.yml przez UI i wklej zawartość z WORKFLOW_FIX.

Po wklejeniu workflow będzie zawierał:
- Fix na laf missing (robust unzip)
- Fix na skip (force build on master/fix)
