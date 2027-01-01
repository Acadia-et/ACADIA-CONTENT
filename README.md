# ACADIA-CONTENT

The educational content and metadata repository for **ACADIA**, a digital learning platform supporting Ethiopian secondary-school and university students.

## Academic coverage

The repository organizes learning materials for:

- **Grades 9–10**
- **Grades 11–12**, including Natural Science and Social Science streams.
- **University**
  - First semester: Natural Science and Social Science.
  - Second semester: Pre-Engineering and Other Natural Science.
- **Entrance-exam preparation**, covering Natural Science and Social Science subjects.

Content availability varies by grade, stream, subject, and unit. Consult the repository index and metadata for the actual available materials.

## Content types

The repository supports:

- `exam`
- `flashcard`
- `past_paper`
- `quiz`
- `short_note`
- `video`

## Repository structure

| Path | Description |
| --- | --- |
| `Grade_9/` – `Grade_12/` | Secondary-school educational content |
| `University/` | University-level educational content |
| `entrance/` | Entrance-exam preparation materials |
| `metadata/` | Shared academic and subject metadata |
| `index.json` | Main content index |
| `packages.json` | Package metadata |
| `version.json` | Content version and update information |
| `Apply-Template.ps1` | PowerShell content-structure template script |

Content folders may contain `metadata.json` files describing subjects, units, chapters, and individual learning materials.

## Content organization

When adding content, preserve the existing directory structure and metadata conventions.

Each learning resource should be placed in its appropriate academic location and content-type folder. Keep the relevant metadata and index information consistent with the actual files.

## Apply-Template.ps1

The `Apply-Template.ps1` script helps create standardized content folders and metadata structures across supported academic areas.

**Important: Review this script before running it.**

- Its base path defaults to the directory containing the script; pass `-BasePath` only when targeting a different checkout.
- It expects its source template materials to be available.
- Recursive removal of directories named `images/` is disabled by default. It runs only when `-RemoveExistingImageFolders` is explicitly supplied, and can permanently remove existing image assets.

Always test scripts on a disposable copy before applying structural changes to important content. Never run destructive cleanup against production content.

See [the content validation and maintainer review guide](docs/CONTENT_VALIDATION.md) for contributor checklists, validation commands, and review requirements.

## Contributing

We welcome meaningful contributions that improve ACADIA's educational content and organization.

1. Place content in the correct grade, stream, subject, unit, and content-type directory.
2. Follow existing naming and folder conventions.
3. Update relevant `metadata.json` files when adding or modifying resources.
4. Update shared metadata and `index.json` when the content structure requires it.
5. Verify that referenced files exist and metadata matches the submitted content.
6. Avoid unnecessary duplicate files and unrelated generated files.
7. Explain the academic level, subject, topic, and changes in your pull request.

Coordinate significant structural changes with the repository maintainers to keep the content index and application integrations consistent.
