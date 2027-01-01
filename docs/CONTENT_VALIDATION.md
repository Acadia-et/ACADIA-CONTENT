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

## Repository naming and path conventions

Use the existing directory names and capitalization exactly as they appear in the repository. Git paths are case-sensitive on many systems, so avoid changing capitalization or spelling when adding content or referencing files.

### Academic directory structure

High-school content is organized by grade:

- `Grade_9/`
- `Grade_10/`
- `Grade_11/Natural_Science/`
- `Grade_11/Social_Science/`
- `Grade_12/Natural_Science/`
- `Grade_12/Social_Science/`

Grades 9 and 10 use subject directories directly under the grade directory. Grades 11 and 12 separate subjects into `Natural_Science` and `Social_Science`.

University freshman content uses the following directory structure:

- `University/Freshman/First_Semester/Natural_Science/`
- `University/Freshman/First_Semester/Social_Science/`
- `University/Freshman/Second_Semester/Other_Natural_Science/`
- `University/Freshman/Second_Semester/Pre_Engineering_Courses/`

Preserve the capitalization of `University`, `Freshman`, `First_Semester`, `Second_Semester`, `Natural_Science`, `Social_Science`, `Other_Natural_Science`, and `Pre_Engineering_Courses`.

### Subject, unit, chapter, and content directories

Follow the existing hierarchy beneath each academic stream:

`grade-or-semester/stream/subject/unit-or-chapter/content-type/`

The exact depth and whether a level is called a unit or chapter depend on the academic section. Follow nearby existing examples rather than introducing a new structure.

Content-type directory names currently used by the repository include:

- `exam/`
- `flashcard/`
- `past_paper/`
- `quiz/`
- `short_note/`
- `video/`

Keep filenames and relative paths consistent with the references in the corresponding JSON files.

### Metadata conventions

The repository uses `metadata.json` at applicable subject, unit, chapter, and content levels. Place metadata at the level it describes, and make sure its subject, unit, chapter, and resource details agree with the actual directory and files.

The root-level `metadata/` directory contains shared metadata files, such as `subjects.json` and `entrance.json`. These shared files are distinct from the `metadata.json` files stored within academic content directories.

`index.json` describes the repository hierarchy and metadata format. `version.json` records repository version information and supported content types. Keep these files consistent with the actual directory structure and supported content.

### Known path inconsistency: Pre_Engineering

There is currently a naming mismatch:

- The actual directory is `University/Freshman/Second_Semester/Pre_Engineering_Courses/`.
- `index.json` currently refers to `University/Freshman/Second_Semester/Pre_Engineering`.

Do not create a second directory to work around this mismatch. Until the repository owner approves a correction, use the existing directory name `Pre_Engineering_Courses` when describing the current filesystem, and treat the `index.json` entry as a documentation/index inconsistency that needs to be resolved.

Also note that `Apply-Template.ps1` contains lowercase `freshman` in some generated URL strings, while the repository directory is capitalized as `Freshman`. Generated paths and URLs should be checked against the actual repository paths before being relied upon.

