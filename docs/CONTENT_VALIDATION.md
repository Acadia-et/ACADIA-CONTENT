# Content validation and review guide

Use this guide for every pull request that adds, edits, moves, or removes ACADIA learning materials. It distinguishes contributor checks from maintainer review. Follow the conventions already used in the affected academic section; do not assume every content type has an identical metadata schema.

## Contributor pre-submission checklist

Complete the checks that apply to your change before requesting review.

### Academic location and naming

- [ ] Confirm the exact academic directory and capitalization from the repository tree.
- [ ] Confirm the correct grade or university semester, stream, subject, unit, and chapter placement.
- [ ] Keep the existing directory hierarchy and content-type folder names; do not create a parallel spelling or capitalization variant.
- [ ] Use the repository's existing filename and identifier conventions. Check nearby working examples before introducing a new pattern.
- [ ] If a directory is moved or renamed, update all affected metadata, indexes, and known references in the same pull request.

### Content and metadata

- [ ] Confirm that the material belongs to the stated grade, stream, subject, unit, and chapter, and that its academic content is accurate and appropriate.
- [ ] Confirm that each changed JSON file parses and contains the required fields for its actual content type and level.
- [ ] Confirm that metadata identifiers, titles, grade/semester, subject, unit/chapter, and content-type values match the material and its location.
- [ ] Keep applicable parent `metadata.json`, shared metadata, `index.json`, and `version.json` consistent with the change.
- [ ] Use only supported content-type names already used by this repository: `exam`, `flashcard`, `past_paper`, `quiz`, `short_note`, and `video`.

### Files, links, and assets

- [ ] Check every local image, PDF, video, JSON, and other asset reference against the actual repository tree.
- [ ] Check path spelling and capitalization exactly; paths may work on a case-insensitive Windows checkout but fail on a case-sensitive deployment.
- [ ] Check that external links are well-formed and that no local link points to a missing, renamed, or removed file.
- [ ] Ensure referenced assets are included in the pull request or already tracked in the repository.
- [ ] Do not add placeholder URLs, empty files, or sample content presented as real learning materials.

### Change safety and pull request evidence

- [ ] Review the diff for accidental deletion, replacement, truncation, or unrelated formatting changes.
- [ ] Do not overwrite or delete existing images, learning materials, or metadata unless the change explicitly requires it and the impact is explained.
- [ ] Read any script that creates, replaces, or removes content before running it. Test it on a disposable copy first.
- [ ] Include a clear summary of what changed and list the affected academic paths.
- [ ] Include useful evidence in the pull request: validation commands and results, screenshots or previews where relevant, and a note about any checks that could not be run.
- [ ] Call out known limitations, migrations, or consumer-facing path changes rather than implying they were verified.

## Contributor validation commands

Run these commands from the repository root.

### Parse all JSON files

The following PowerShell check validates JSON syntax only. It does not validate schemas, required metadata, or whether referenced files exist.

```powershell
$failed = @()
$jsonFiles = @(Get-ChildItem -LiteralPath . -Recurse -File -Filter *.json)

if ($jsonFiles.Count -eq 0) {
    Write-Error "No JSON files were found to validate."
    exit 1
}

foreach ($file in $jsonFiles) {
    $filePath = $file.FullName
    try {
        Get-Content -LiteralPath $filePath -Raw |
            ConvertFrom-Json -ErrorAction Stop |
            Out-Null
        Write-Host "OK   $filePath"
    }
    catch {
        $failed += $filePath
        Write-Host "FAIL $filePath : $($_.Exception.Message)"
    }
}

if ($failed.Count -gt 0) {
    Write-Error "$($failed.Count) JSON file(s) failed validation."
    exit 1
}

Write-Host "All $($jsonFiles.Count) JSON file(s) passed syntax validation."
```

### Review the Git change set

```powershell
git status --short
git diff --check
git diff --stat
git diff
```

Check that only intended paths are changed and that no credentials, private student information, local machine paths, or unrelated generated files are included.

## Maintainer review checklist

Maintainers should inspect the actual patch and repository state, not rely only on the contributor's description.

### Structure and academic correctness

- [ ] Review the changed materials in context of the correct grade, semester, stream, subject, unit, and chapter.
- [ ] Check academic accuracy, completeness, clarity, and consistency with the intended curriculum.
- [ ] Compare new paths and filenames with neighboring content and existing naming conventions.
- [ ] Confirm that content types and metadata fields match the formats currently consumed by the application.

### Indexes, references, and path changes

- [ ] Compare every changed or newly introduced academic path with `index.json`, `version.json`, parent metadata, and known application references.
- [ ] Verify that every referenced local file and directory exists with exactly matching capitalization.
- [ ] For renames, inspect all references and consumers before approval; avoid case-only renames unless the Git change and downstream behavior are verified.
- [ ] Check the actual filesystem tree for duplicate or near-duplicate paths before accepting a proposed correction.
- [ ] Treat path changes as potentially application-facing. Confirm compatibility or coordinate a consumer migration before merging.

### Automation and destructive operations

- [ ] Read the full relevant script and inspect every overwrite, recursive enumeration, copy, move, and delete operation.
- [ ] Confirm the script's target/base path resolves to the intended checkout and cannot silently target a developer-specific or production directory.
- [ ] Protect existing images and learning materials. Require an explicit, reviewed reason for deletion and a backup or disposable test target.
- [ ] Verify whether cleanup is opt-in and that the default invocation preserves existing assets.
- [ ] Do not execute destructive cleanup against production content as part of review.

### Validation and final diff

- [ ] Run JSON syntax validation and any available schema/reference checks relevant to the changed files.
- [ ] Run script validation in an available PowerShell runtime; if unavailable, record that the script was only statically inspected.
- [ ] Run `git diff --check` and inspect the complete diff, including deletions and generated files.
- [ ] Confirm the pull request description accurately lists changed paths, validation actually performed, and remaining limitations.
- [ ] Request clarification or changes when evidence is missing; do not infer test success from a contributor's summary alone.

## Repository conventions and known implementation details

### Academic directory structure

High-school content is organized by grade:

- `Grade_9/`
- `Grade_10/`
- `Grade_11/Natural_Science/`
- `Grade_11/Social_Science/`
- `Grade_12/Natural_Science/`
- `Grade_12/Social_Science/`

Grades 9 and 10 use subject directories directly under the grade directory. Grades 11 and 12 separate subjects into Natural Science and Social Science.

University freshman content currently uses:

- `University/Freshman/First_Semester/Natural_Science/`
- `University/Freshman/First_Semester/Social_Science/`
- `University/Freshman/Second_Semester/Other_Natural_Science/`
- `University/Freshman/Second_Semester/Pre_Engineering_Courses/`

The `index.json` Pre-Engineering entry has been aligned with the existing `Pre_Engineering_Courses` directory. Keep both the index and filesystem path consistent in future changes.

### Metadata and content types

The repository uses `metadata.json` at applicable subject, unit, chapter, and content levels. The root `metadata/` directory contains shared metadata such as `subjects.json` and `entrance.json`; these are distinct from nested `metadata.json` files.

The exact hierarchy depth and whether a level is called a unit or chapter can vary by academic section. Follow nearby working examples instead of assuming a universal layout.

### Apply-Template.ps1 safety and usage

The script now defaults its base path to the directory containing the script (`$PSScriptRoot`) and accepts an optional `-BasePath` override. Its University filesystem paths and generated raw-content URLs use the repository's `Freshman` capitalization.

Recursive removal of directories named `images` remains available only when the caller explicitly supplies `-RemoveExistingImageFolders`. The default invocation does not run that cleanup. Because the opt-in operation is still destructive, maintainers should require a disposable test copy and an explicit reason before using it; do not run it against production content.

The script expects its source template materials to be present. Inspect its generated metadata and copied sample assets before treating output as publishable learning content.
