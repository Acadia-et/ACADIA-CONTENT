# Content validation guide

Use this checklist before opening a pull request that adds or changes ACADIA learning materials.

## 1. Check JSON syntax

From the repository root, run the following in PowerShell. It parses every JSON file and reports files that cannot be read as valid JSON.

```powershell
$failed = @()
$jsonFiles = @(Get-ChildItem -LiteralPath . -Recurse -File -Filter *.json)

if ($jsonFiles.Count -eq 0) {
    Write-Error "No JSON files were found to validate."
    exit 1
}

foreach ($file in $jsonFiles) {
    try {
        Get-Content -LiteralPath $file.FullName -Raw |
            ConvertFrom-Json -ErrorAction Stop |
            Out-Null
        Write-Host "OK   $($file.FullName)" -ForegroundColor Green
    }
    catch {
        $failed += $file.FullName
        Write-Host "FAIL $($file.FullName): $($_.Exception.Message)" -ForegroundColor Red
    }
}

if ($failed.Count -gt 0) {
    Write-Error "$($failed.Count) JSON file(s) failed validation."
    exit 1
}

Write-Host "All $($jsonFiles.Count) JSON file(s) passed syntax validation." -ForegroundColor Green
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

Read any content-generation script before running it. Confirm its configured base path and review operations that overwrite or delete files. In particular, `Apply-Template.ps1` recursively removes directories named `images/` beneath the subject, unit, and chapter paths it processes; this can remove existing image assets. Test automation on a disposable copy or backup first, and verify the resulting folder structure and metadata before using the generated content.

## 6. Validate file references and directory consistency

JSON parsing confirms that a file is syntactically valid; it does not confirm that its paths point to real repository resources. For each changed JSON or metadata file:

- Identify the path base defined by the relevant content format or consuming application. Resolve relative paths from that base, not automatically from the repository root or the current shell directory.
- Confirm that every local file or directory reference resolves to an existing target in the repository.
- Match path spelling and capitalization exactly against the repository tree. This is especially important for deployments and tools running on case-sensitive filesystems.
- Check that referenced resource files are included in the change or already tracked in the repository, and that links do not point to removed or renamed resources.
- When moving or renaming a resource, update every affected metadata file, subject/unit/chapter index, and other known reference in the same change.
- Check that metadata identifiers and descriptive fields agree with the actual subject, unit, chapter, content type, and target resource.

Do not treat a successful JSON syntax check as proof that file references are valid. ACADIA's path conventions and the exact reference base can differ between content formats, so follow the applicable format and existing working examples rather than assuming one universal relative-path rule.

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

Also note that `Apply-Template.ps1` builds University output paths using lowercase `freshman` and writes lowercase `freshman` into some generated resource paths, while the repository directory is capitalized as `Freshman`. This can create inconsistent paths on case-sensitive filesystems. Review and correct the script's path casing before relying on its generated University content.

