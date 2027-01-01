# Content validation guide

Use this checklist before opening a pull request that adds or changes ACADIA learning materials.

## 1. Check JSON syntax

From the repository root, run the following in PowerShell. It parses every JSON file and reports files that cannot be read as valid JSON.

```powershell
$failed = @()

Get-ChildItem -Path . -Recurse -File -Filter *.json |
    ForEach-Object {
        try {
            Get-Content -LiteralPath $_.FullName -Raw |
                ConvertFrom-Json -ErrorAction Stop |
                Out-Null
            Write-Host "OK   $($_.FullName)" -ForegroundColor Green
        }
        catch {
            $failed += $_.FullName
            Write-Host "FAIL $($_.FullName): $($_.Exception.Message)" -ForegroundColor Red
        }
    }

if ($failed.Count -gt 0) {
    Write-Error "$($failed.Count) JSON file(s) failed validation."
    exit 1
}

Write-Host "All JSON files passed syntax validation." -ForegroundColor Green
```

This checks JSON syntax only. It does not prove that a file follows ACADIA's metadata schema or that referenced learning resources exist.

## 2. Check the content location

Confirm that each resource is stored under the correct academic level, grade or university semester, stream, subject, unit or chapter, and content-type directory. Follow the existing naming conventions in the surrounding folders rather than creating a new convention.

## 3. Check metadata and indexes

For each changed resource:

- Confirm that its metadata describes the actual subject, unit or chapter, and resource.
- Confirm that referenced filenames and relative paths match files present in the repository.
- Update the relevant parent metadata and shared index when the repository's existing structure requires it.
- Keep content-type values consistent with the repository's supported types: `exam`, `flashcard`, `past_paper`, `quiz`, `short_note`, and `video`.

Do not add placeholder links or claim that sample files contain real learning materials.

## 4. Review changes before submitting

From the repository root, inspect the change set:

```powershell
git status --short
git diff --check
git diff --stat
git diff
```

Check that the pull request contains only the intended files. Avoid committing local machine paths, credentials, private student information, or unrelated generated files.

## 5. Treat automation carefully

Read any content-generation script before running it. Confirm its configured base path and review operations that overwrite or delete files. Test automation on a disposable copy or backup first, and verify the resulting folder structure and metadata before using the generated content.
