This guide provides detailed information about configuring complex Stroop experiments in StroopApp.

## Configuration Reference

### Complete Parameter List
   Category               | Parameter            | Type    | Range                     | Default | Description                                                                                     |
 |------------------------|----------------------|---------|---------------------------|---------|-------------------------------------------------------------------------------------------------|
 | **General**            | Profile name         | String  | 1 - 255 characters          | New profile | Name of the profile                                                        |
 |                        | Task language        | List    | English / Français | English | Select the language of the instructions and the words displayed for the task                     |
 | **Conflict**           | Congruence (%)       | Integer | 0 - 100                     | 50      | Percentage of congruent trials                                                                  |
 | **Timing (ms)**        | Fixation duration    | Integer | 1 - ∞                      | 100     | Duration of the fixation cross display                                                          |
 |                        | Max response time    | Integer | 1 - ∞                       | 400 | Maximum allowed response time per trial                                                         |
 |                        | **Trial Duration (calculated)** | Integer | - | - | **Calculated as:** Fixation Duration + Visual Cue Duration (if enabled) + Max Response Time |
 | **Visual Cues**        | Add visual cue       | Boolean | True / False                | False   | Enable or disable visual cues for task-switching                                                |
 |                        | Visual cue duration  | Integer | 0 - ∞                       | 0 | Duration of visual cue display (if enabled)                                                     |
 |                        | Circle (%)           | Integer | 0 - 100                     | 50      | Percentage of trials with circle cue (name the ink color)                                       |
 |                        | Square (%)           | Integer | 0 - 100                     | 50      | Percentage of trials with square cue (read the word). **Note:** Square % = 100 - Circle %        |
 |                        | Switch (%)           | Integer | 0 - 100                     | 50      | Percentage of trials where the cue switches from the previous trial                             |
                  
---

### Calculation Mode
The **Calculation Mode** determines which parameters are **editable** and which are **automatically calculated**:
 | Mode               | Editable Parameters                                                                 | Calculated Parameters                                                                                     |
 |--------------------|-------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
 | **Trial Count**    | - Trial count<br>- Fixation duration<br>- Max response time<br>- Visual cue duration | - Task duration (Hours, Minutes, Seconds) = Trial count × Trial Duration (calculated)                  |
 | **Task Duration**  | - Task duration (Hours, Minutes, Seconds)<br>- Fixation duration<br>- Max response time<br>- Visual cue duration | - Trial count = Task duration (in ms) / Trial Duration (calculated)                                      |

**Default mode:** *Trial Count*

- **Trial Count mode**: You set the number of trials, and the total task duration is calculated automatically.
- **Task Duration mode**: You set the total duration (Hours, Minutes, Seconds), and the number of trials is calculated automatically.

 | Parameter            | Type    | Range                     | Default | Description                                                                                     |
 |----------------------|---------|---------------------------|---------|-------------------------------------------------------------------------------------------------|
 | Calculation mode     | Enum    | Trial count / Task duration | Trial count | How trials are calculated (by count or duration)                                               |
 | Trial count          | Integer | 1 - ∞                     | 10      | Number of trials (used in Trial Count mode)                                                     |
 | Averaging interval   | Integer | 1 - ∞                     | 5       | Grouping interval for statistics (must divide total trial count)                         |
 | Hours                | Integer | 0 - ∞                     | 0       | Hours for task duration (used in Task Duration mode)                                            |
 | Minutes              | Integer | 0 - 59                    | 0       | Minutes for task duration (used in Task Duration mode)                                          |
 | Seconds              | Integer | 0 - 59                    | 5       | Seconds for task duration (used in Task Duration mode)                                          |

---

## Next Steps

- [Data Output Format](https://github.com/MylanBeghin/StroopApp/wiki/Data-Output) - Understand your exported data
- [Usage Guide](https://github.com/MylanBeghin/StroopApp/wiki/Usage) - Return to basic workflow