# Configuration reference

`osd-osd.ps1` reads JSON from `config.json` beside the script by default. Use `-ConfigFile` to select another JSON filename. Relative filenames resolve from the script folder.

Start from `config.example.json`. The example includes `PreviewPercent` and `PreviewStep`. These values appear only when the script cannot connect to a task sequence. The script still reads real device and network information in this mode. Do not use live preview mode in a shared or recorded demonstration. Use the static preview image for synthetic data.

## Display text

| Key | Type | Purpose |
|---|---|---|
| `CompanyName` | string | Organization name shown beside the built-in brand mark. |
| `DepartmentName` | string | Department text shown below the organization name. The script displays it in uppercase. |
| `Headline` | string | One or two headline lines separated by `|`. |
| `OsName` | string | Operating system label below the headline. |
| `StatusPill` | string | Status text in the pill at the top right. |
| `InfoMessage` | string | Message in the information bar above the footer. |
| `SupportTitle` | string | Support heading in the footer. |
| `SupportText` | string | Support details in the footer. |
| `DomainName` | string | Optional fixed domain name. When empty, the script checks task sequence, domain membership, and DNS data. |
| `LogoPath` | string | Optional image filename relative to the script folder. A valid image replaces the built-in brand mark. |

## Behavior

| Key | Type | Purpose |
|---|---|---|
| `HideSCCMProgress` | boolean | Hides the standard ConfigMgr task sequence progress window when set to `true`. |
| `AutoCloseOnCompletion` | boolean | Closes the display a few seconds after the success path sets `TSBackgroundState` to `Complete`. |
| `PreviewPercent` | integer | Percentage shown only when no task sequence is detected. |
| `PreviewStep` | integer | Active step ID shown only when no task sequence is detected. |

The display shows elapsed time but does not show a numbered task sequence step or a remaining-time estimate. The phase labels and progress bar show deployment position without relying on step timing estimates.

The NETWORK card uses the Segoe Fluent Icons `Network` glyph (U+E968) when that font is installed. If it is unavailable, OSD-OSD draws a built-in network-node icon instead. The display does not require an additional font in Windows PE.

The script starts the task sequence display with `PreviewPercent` and `PreviewStep` when no task sequence is detected. It does not replace the hardware and network values with synthetic values.

The task sequence sets `TSBackgroundState` to `Running`, `Complete`, or `Failed`. The display reads the final state and any failure details. See [task sequence error handling](error-handling.md).

## Theme

Colors use HTML hex strings such as `#0B1220`.

| Key | Purpose |
|---|---|
| `Background` | Base background color. |
| `CardBackground` | Card background color. |
| `TextPrimary` | Main text color. |
| `TextSecondary` | Supporting text color. |
| `AccentColor` | Active and highlighted elements. |
| `SuccessColor` | Completed elements. |

The script uses built-in fallback colors when a theme value is empty or invalid.

## Steps

Each entry has an integer `Id`, `Name`, and `Keywords` value. The optional fields are `ShortName`, `TimelineName`, `Description`, `DoneText`, and `StatusText`.

The top segmented bar uses `ShortName` when set. Otherwise it uses `Name`. The sidebar uses the first non-empty value from `TimelineName`, `ShortName`, and `Name`.

`Keywords` can be a string separated by `|`, `;`, or `,`, or an array of strings. Matching is case-insensitive and uses substring matching against `_SMSTSCurrentActionName`. The active step moves forward and the script saves its ID in `TSBackgroundCurrentStep`.

## Data displayed

The script reads task sequence variables through `Microsoft.SMS.TSEnvironment`. It reads the current action, computer name, next instruction pointer, and instruction table size. It queries local hardware and network information with [`Get-CimInstance`](https://learn.microsoft.com/powershell/module/cimcmdlets/get-ciminstance?view=powershell-5.1).

The overall percentage is calculated from the next instruction pointer and instruction table size. It is a position indicator. It may not represent the amount of work remaining in a task sequence with branches or skipped actions.

## Security

Ctrl+Shift+D opens a read-only diagnostic summary. It does not start a command prompt. See [the review](review.md) and [task sequence error handling](error-handling.md).
