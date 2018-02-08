In the following tables, all possible settings are explained. If you find any
settings that are not listed here, that means they are "beta" or "not implemented yet".

All settings are preceeded by `typescriptHero`.

### General

These settings do not have a prefix.

| Setting    | Description                                                                             |
| ---------- | --------------------------------------------------------------------------------------- |
| verbosity  | The log level that the extension writes its messages to the output channel and the file |

### Import Organizer

The following settings do have the prefix `imports`. So an example setting could be
`typescriptHero.imports.stringQuoteStyle`.

| Setting                               | Description                                                                                   |
| ------------------------------------- | --------------------------------------------------------------------------------------------- |
| disableImportSorting                  | Disable sorting during organize imports action                                                |
| disableImportRemovalOnOrganize        | Disable removal unsed imports during organize imports action                                  |
| ignoredFromRemoval                    | Imports that are never removed during organize import (e.g. react)                            |
| insertSpaceBeforeAndAfterImportBraces | If the extension should place spaces into import braces (`{Symbol}` vs `{ Symbol }`)          |
| insertSemicolons                      | If the extension should add a semicolon to the end of a statement                             |
| grouping                              | The groups that are used for sorting the imports (description below)                          |
| multiLineWrapThreshold                | The threshold, when imports are converted into multiline imports                              |
| multiLineTrailingComma                | When multiline imports are created, `true` inserts a trailing comma to the last line          |
| organizeOnSave                        | Enable or disable the `organizeImports` action on a save of a document                        |
| organizeSortsByFirstSpecifier         | When organizing runs, sort by first specifier/alias (if any) instead of module path           |
| removeTrailingIndex                   | Remove trailing `/index` from imports, since that is javascript default to look there         |
| stringQuoteStyle                      | The string delimiter to use for the imports (`'` or `"`)                                      |

### Code outline view

The following settings do have the prefix `codeOutline`. So an example setting could be
`typescriptHero.codeOutline.enabled`.

| Setting   | Description                                                                |
| --------- | -------------------------------------------------------------------------- |
| enabled   | Defines if the view should actually parse the opened documents             |
