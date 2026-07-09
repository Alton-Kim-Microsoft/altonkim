---
name: deploy-dll
description: Copy a built project's dll/pdb/xml from the snrcode build output directory into the local Serp bin so changes can be tested with runserp.cmd. Use when the user asks to "deploy" a project's DLLs, copy build output to Serp, or prepare a project for local SERP testing (e.g., "deploy-dll SharedComponents", "copy Hosting.Serp.Core to Serp bin").
---

# Deploy DLL to Serp Bin

Copy the built artifacts (`.dll`, `.pdb`, `.xml`) from a project's build output to the local Serp runtime directory so changes can be tested with `runserp.cmd`.

The user will provide either a **project name** (e.g., `SharedComponents`, `Shared`, `Hosting.Serp.Core`) or a **csproj path** (e.g., `path\to\Shared.csproj` — strip the directory and `.csproj` extension to get the project name). Multiple project names can be provided space-separated to deploy several at once.

## Paths

- **Build output:** `Q:\src\snrcode\target\artifacts\bin\<ProjectName>\debug\`
- **Serp bin (destination):** `Q:\src\snrcode\target\distrib\debug\amd64\app\Serp\bin\`
- **Allowed DLL list:** `Q:\src\snrcode\private\frontend\Serp\app\App_Data\AllowedDllList.txt`

## Critical Pre-Deployment Checks

Before copying anything, you **must** perform both of these checks for each project:

1. **Answer-project exclusion** — If the project lives under `private\frontend\Answers\services\` (e.g., `TestAnswer`, `Shared`, etc. under the `services` directory), do **NOT** copy it to Serp bin. Serp picks up answer DLLs automatically from the build output. Still build the project so the updated DLL is generated, but skip the copy step.

2. **AllowedDllList check** — Check `AllowedDllList.txt` for the assembly name. Only copy to Serp bin if the assembly is listed there. If it's not listed, Serp will pick it up automatically from the build output — no manual copy is needed. Always build the affected projects regardless, so the updated DLLs are generated.

Use grep (or `Select-String`) against `AllowedDllList.txt` to verify before copying. Report the check result to the user.

## Deployment Steps

For each project the user requests:

1. Resolve project name → assembly name (see lookup table below; for unlisted projects, the assembly name is usually `Microsoft.Search.Frontend.<ProjectName>` but verify by listing files in `Q:\src\snrcode\target\artifacts\bin\<ProjectName>\debug\`).

2. Run the two pre-deployment checks above.

3. If both checks pass (not an answer project, AND listed in `AllowedDllList.txt`), copy the artifacts. From PowerShell (the default shell on this Windows environment) use `Copy-Item`:

   ```powershell
   Copy-Item -Path "Q:\src\snrcode\target\artifacts\bin\<ProjectName>\debug\<AssemblyName>.dll",`
                   "Q:\src\snrcode\target\artifacts\bin\<ProjectName>\debug\<AssemblyName>.pdb",`
                   "Q:\src\snrcode\target\artifacts\bin\<ProjectName>\debug\<AssemblyName>.xml" `
             -Destination "Q:\src\snrcode\target\distrib\debug\amd64\app\Serp\bin\" `
             -ErrorAction SilentlyContinue
   ```

   If you're using Git Bash / WSL inside the session instead, the equivalent is:

   ```bash
   cp Q:/src/snrcode/target/artifacts/bin/<ProjectName>/debug/<AssemblyName>.{dll,pdb,xml} \
      Q:/src/snrcode/target/distrib/debug/amd64/app/Serp/bin/ 2>/dev/null
   ```

4. Report exactly which files were copied (or which step was skipped and why — e.g., "skipped copy: `<AssemblyName>` not in AllowedDllList.txt — Serp will load it from build output automatically").

## Common Project Names and Their Assembly Names

| Project Name      | Assembly Name                                          |
|-------------------|--------------------------------------------------------|
| SharedComponents  | Microsoft.Search.Frontend.SharedComponents             |
| Shared            | Microsoft.Search.Frontend.AnswerServices.Shared        |
| Hosting.Serp.Core | Microsoft.Search.Frontend.Hosting.Serp.Core            |
| Test              | Microsoft.Search.Frontend.AnswerServices.Test          |

For projects not in this table, list the contents of `Q:\src\snrcode\target\artifacts\bin\<ProjectName>\debug\` and pick the `Microsoft.Search.Frontend.*.dll` (excluding `.Test.dll` / `.Tests.dll` unless the user is deploying a test assembly).

## Example

User: `deploy-dll SharedComponents`

Action:

1. `SharedComponents` is not under `private\frontend\Answers\services\` ✅
2. Check `AllowedDllList.txt` for `Microsoft.Search.Frontend.SharedComponents` — present ✅
3. Copy:
   ```powershell
   Copy-Item -Path "Q:\src\snrcode\target\artifacts\bin\SharedComponents\debug\Microsoft.Search.Frontend.SharedComponents.dll",`
                   "Q:\src\snrcode\target\artifacts\bin\SharedComponents\debug\Microsoft.Search.Frontend.SharedComponents.pdb",`
                   "Q:\src\snrcode\target\artifacts\bin\SharedComponents\debug\Microsoft.Search.Frontend.SharedComponents.xml" `
             -Destination "Q:\src\snrcode\target\distrib\debug\amd64\app\Serp\bin\"
   ```
4. Report: "Copied SharedComponents (.dll/.pdb/.xml) to Serp\bin."

## Notes

- The destination directory must exist (it's created by a full `dotnet build` of the repo). If it doesn't exist, instruct the user to run a full `dotnet build` first rather than creating it manually.
- If the destination doesn't have the file yet, `Copy-Item` will create it.
- Do **not** create or modify files in `Q:\src\snrcode\private\frontend\Serp\AppResources\Content\Static\SDCH\` — those are generated.
