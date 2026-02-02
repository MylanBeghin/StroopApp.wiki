This guide explains the structure of exported data files from StroopApp.

## Export File Location

Results are saved to:
```
[ExportFolder]/Results/[ParticipantID]/[Date]/
    [ParticipantID]_[Timestamp].xlsx
```

**Example**:
```
C:\StroopData\Results\P001\2026-01-28\
    P001_2026-01-28_14-35-22.xlsx
```

## Excel File Structure

Each Excel file contains **one sheet** with the following columns.

**Note**: Column headers are displayed in the language selected in the application (English or French). The examples below show English headers.

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| **Participant ID** | String | Participant identifier | `"12"` |
| **Profile Name** | String | Experiment profile name | `"Basic profile"` |
| **Block** | Integer | Block number (1-indexed) | `1` |
| **Trials** | Integer | Trial number within block | `42` |
| **Congruence** | Boolean | Is trial congruent? | `TRUE` |
| **Visual cue** | String | Cue shape shown (if enabled) | `"Circle"` or `"Square"` or `"null"` |
| **Expected answer** | String | Correct answer | `"Red"` |
| **Given answer** | String | Participant's actual response | `"Blue"` |
| **Response validity** | Boolean | Was response correct? | `FALSE` |
| **Response time (ms)** | Double | Response time in milliseconds | `289,1284` |

## Column Details

### Participant ID
- String identifier from participant creation
- Used for organizing data by participant
- Stored in folder structure: `Results/{ParticipantId}/{Date}/`

### Profile Name
- Name of the experiment profile used
- Useful when running multiple configurations

### Block
- Block number (starts at 1)
- Increments for each experiment run with same participant
- Groups trials into experimental sessions

### Trials
- Trial number within the current block
- Resets to 1 for each new block
- Sequential counter for individual stimuli presentations

### Congruence
- `TRUE` (or localized equivalent): Word meaning matches ink color
- `FALSE`: Word meaning differs from ink color

**Example**:
- Word "RED" in red ink = `TRUE`
- Word "RED" in blue ink = `FALSE`

### Visual cue
- `"Square"` (localized): Read-word task cue
- `"Circle"` (localized): Name-color task cue
- Empty if visual cues disabled for this profile

**Translation examples**:
- English: `"Square"`, `"Circle"`
- French: `"Carré"`, `"Cercle"`

### Expected answer
- The correct color name for this trial
- Based on task rules (cue type, congruence settings)
- English only

**Examples**:
- Square cue + word "RED" = Expected: `"Red"` (read word)
- Circle cue + word "RED" in blue = Expected: `"Blue"` (name color)

### Given answer
- The key the participant actually pressed
- Mapped to color name (e.g., "D" key = `"Red"`)
- Empty if no response within timeout period

### Response validity
- `TRUE`: Expected answer matches given answer
- `FALSE`: Expected answer differs from given answer
- Empty/null: No response (timeout)

### Response time (ms)
- Time in milliseconds from word appearance to key press
- Decimal precision (e.g., `78.1295`)
- Empty/null if no response (timeout)
- Measured with high precision using `Stopwatch`

## File Organization

Exported files are organized in the following structure:

    [ExportFolder]/
    ├── Results/
    │   └── [ParticipantId]/
    │       └── [yyyy-MM-dd]/
    │           └── [ParticipantId]_[yyyy-MM-dd_HH-mm-ss].xlsx
    └── Archived/

**Example path**: `C:\Documents\Results\12\2026-02-02\12_2026-02-02_14-30-45.xlsx`

### Participant Deletion

When you delete a participant in StroopApp:
- Their data is **moved** to `[ExportFolder]/Archived/[ParticipantID]/`
- Original files are preserved
- Not permanently deleted

## Next Steps

- [Return to Usage Guide](https://github.com/MylanBeghin/StroopApp/wiki/Usage)
- [Advanced Configuration](https://github.com/MylanBeghin/StroopApp/wiki/Experiments)