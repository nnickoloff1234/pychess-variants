## ADDED Requirements

### Requirement: One keyboard help dialog for every board page
Every board page (round, analysis, study, embed, puzzle, both two-board pages) SHALL open the
same help dialog with `?`, built by one module, listing the sections that page supplies. The
dialog SHALL close with Escape or `?`, and SHALL return focus to the element that had it when the
dialog opened.

#### Scenario: Analysis and round open the same dialog
- **WHEN** `?` is pressed on an analysis page and on a round page
- **THEN** both dialogs are drawn by the same module, each with its own page's sections

#### Scenario: Lists unchanged by the merge
- **WHEN** the dialog opens on any board page after the merge
- **THEN** it lists the same sections and keys as before the merge

#### Scenario: Focus comes back
- **WHEN** the dialog is closed with Escape
- **THEN** focus is on the element that had it before the dialog opened
