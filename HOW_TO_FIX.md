# Fix for Aseprite builder CMake errors

## Errors
```
include could not find ... laf/cmake/c_flag_overrides.cmake
Your Aseprite repository looks incomplete.
```

## Root cause
- `download_url` empty due to GitHub API rate limit (no token)
- `unzip -d aseprite` creates nested folder `aseprite/Aseprite-vX-Source/`
- No validation of `laf` folder before cmake

## Fix applied in WORKFLOW_FIX/aseprite_build_deploy.yml
- Use GITHUB_TOKEN for API
- Validate download URL
- Robust unzip handling nested folder
- Validate laf/cmake/c_flag_overrides.cmake exists, fallback to git clone --recursive
- Versioned Skia cache

To apply: copy WORKFLOW_FIX/aseprite_build_deploy.yml to .github/workflows/aseprite_build_deploy.yml

Due to GitHub restriction, GitHub App token without `workflows` permission cannot push workflow files directly, so this PR contains the fix in WORKFLOW_FIX/ folder. Please manually copy it.

Alternatively reconnect GitHub in Arena with `workflows` permission and push the original fixed branch arena/019fc3b4-aseprite-builder
