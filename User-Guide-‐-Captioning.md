# Captions in Text Files vs JSON Files

The AI training software (OneTrainer, kohya scripts, etc.) usually expects captions for each image in a `.txt` file in the same folder and with the same name as the image.

One of qapyq's key concepts is saving the captions to intermediate `.json` files. These are structured text files that allow saving multiple captions and other data per image, acting like a small database for each image.

When trying out training with different sets of captions, the contents of the `.txt` files can quickly be replaced with entries from the `.json` files. The old captions are not lost, as they remain in the `.json` files.

This way, captions can also be modular. For example, the originally generated tags can be stored as `tags`, and a manually refined version as `refined`. Another set of tags, which are used to guide a VLM, are stored as `grounding`. Quality descriptions like "blurry" or "noise" can be stored as `quality` and another entry can be made for different activation tokens. Each entry can be used for filtering and finally, the entries are joined together and exported to the `.txt` file.

Additionally, different captioning models might recognize different aspects on images. The `.json` files can store all versions, enabling us to inspect the differences. Afterwards, an LLM can summarize all captions into one, leveraging each model's strengths.

JSON files can be read and edited with any text editor. Just make sure to include all the necessary commas and brackets.


# Caption Window

The Caption Window allows manual editing of captions. It works best with lists of comma-separated tags.

The current caption is shown in the text field in the bottom half of the window. Directly above it are the `bubbles`, which mirror the content from the text field and allow for fast deletion and reordering using the mouse (drag & drop).<br>Clicking on a bubble will select the respective tag and focus the text field for writing.<br>
Clicking on a bubble while holding `CTRL` will move that tag after the selected tag (where the text cursor is).

You can move the cursor and navigate between tags inside the caption text by pressing `ALT`+`Arrow keys`.<br>
Pressing only the `ALT` key will select the current tag. `ALT`+`Delete` removes the current tag.

The Caption Window can also be used to define rules for the automatic modification of tags.

## Loading and Saving Captions
At the bottom right of the window, select where to load the captions from, and where to save them to. You can select either:
* A `.txt` file with the same name as the image, in the same folder.
* A named entry in the `.json` file.

For `.json` entries you also have to specify a name. The stored caption can later be referenced in templates using this name (e.g. `{{tags.name}}`).

### Saving
The save button turns red when a caption is edited, indicating that the displayed text hasn't been saved yet.<br>
Edited captions are kept in memory even when another image is selected. However, **when a new file or directory is loaded, changes are lost!**

When `Ctrl+S` is pressed while the Caption Window is focused, or the save button is clicked, the current text is saved to the selected destination.

By default, the save destination is synchronized with the source: Changing the loading source will also change the destination.<br>
Use the toggle button to the left of the save button to change the destination separately.

On the right side there's another toggle button for automatically selecting the next image after saving.

### Icons in Gallery
The Gallery Window shows little icons for the caption state:
* A white icon means that a `.txt` file exists.
* A red icon means that the caption was edited but hasn't been saved yet.
* With a green icon, the caption was edited and saved.


## Autocomplete
When typing, a popup will automatically open and show suggestions for completing a tag.
- Press `Ctrl+Space` to open the suggestions manually.
- Press `Esc` to close the popup.
- Press `Tab`/`Shift+Tab` or the `Arrow Keys` to navigate between suggestions.
- Press `Enter` to accept a suggestion and insert the tag.
  - It will automatically add a separator (e.g. `, `) when the cursor is at the end of a line.
  - Press `Ctrl+Enter` to prevent adding the separator.

Suggestions with an arrow are aliases: `alias → tag`<br>
When pressing `Enter`, the tag on the right side of the arrow is inserted.<br>
Press `Shift+Enter` to insert the alias instead.

Autocomplete uses fuzzy search and can provide suggestions even when you only type a short part of a tag or when you make a spelling mistake. It can auto-correct typos and handle some shortcuts.<br>
For example: Type `look a vi` and `looking at viewer` will be suggested. This works best when the words are already in the correct order.

When inserting a tag, it needs to find out which words to replace. This detection can fail when similar words are present. But when text is selected (for example after navigating with `Alt+Arrow Keys`), accepting a suggestion will replace exactly the selected text.<br>
Accept a suggestion with `Alt+Enter` to completely replace the current tag.

Tags from your groups are automatically included in the suggestions.<br>
To load more tags from CSV files, see [Setup Autocomplete](https://github.com/FennelFetish/qapyq/wiki/Setup#setup-autocomplete).


## Token Counter
You can enable the CLIP token counter in the burger menu in the bottom left corner of the Caption Window. Whenever a change is made to the text, the counter at the bottom of the window is updated. The tokenizer runs on the CPU and consumes no VRAM.

Additionally, red lines appear inside the text at intervals of 75 tokens - or at the beginning of new lines. They mark the boundaries where the text would be split into separate chunks when used for training with an increased token count of 150, 225, etc.

Other text encoders, like T5, have such a high maximum length that I think it's unnecessary to count the tokens.


## Rules

When clicking the `Apply Rules` button at the bottom of the window, it will apply the current rules to the current caption. The groups and conditionals described in the next chapters are also part of the rules.

The rules are applied in this order:
1. Full text search and replace
2. Mutually exclusive tags are removed (as specified in the groups).
3. Banned tags are removed.
4. Conditionals are evaluated and their actions executed from top to bottom.
5. Tags are sorted (if selected).
6. Tags are combined (as specified in the groups).
7. Implications are removed (if selected).
8. Duplicate tags and subsets are removed (if selected).
9. Prefix is added in the front. Suffix is added at the end.


### Search and Replace
Enter your search text in the left cell of the table, press `Enter`, write the replacement text in the right cell, and press `Enter` again. After adding an entry, a new row will appear.<br>
To delete text from the caption, leave the replacement text empty. You might need to include space characters in the search pattern.

The search patterns support regex and they are matched against the full text of the caption. This is relevant only for advanced regex patterns, as they may match across separators/punctuation.

But note that the `.` (point) character has a special meaning in regex and will match any single character. If you want to use a `.` in the search pattern, you have to escape it with a backslash like: `\.`<br>
For a quick reference and for testing regex patterns see [regex101.com](https://regex101.com).

The order in which the processing happens is defined by the order in which the patterns are added, and currently there's no way to change that order through the GUI (it can be changed in the .json file after saving the rules). As the list is sorted alphabetically, the GUI might display it in the wrong order.

#### Referencing patterns in replacement
When you use groups in the pattern (with parentheses like `prefix (.+?) suffix`), you can reference the captured text in the replacement with a variable `{{0}}`. You can reference multiple groups. They are numbered sequentially, starting at 0.

You can transform the captured text with [template functions](https://github.com/FennelFetish/qapyq/wiki/User-Guide-%E2%80%90-Captioning#functions): `{{0:upper}}`

**Example:**<br>
This pattern removes dots from quoted URLs because these dots would start a new sentence when `.` is set as the caption separator.<br>
Pattern: `"([^"]+?)"`<br>
Replacement: `"{{0#replace:.:}}"`<br>
You can then use a conditional rule with "Remove tags containing": `text ,name ,word ,tag ,watermark` to remove all sentences that mention watermarks.

### Banned Tags
Banned tags are removed from the caption.

To add tags to the banned list, place the text cursor on the tag and click the `Ban` button.<br />
You can also drag bubbles into the area for the banned tags. This list is sorted alphabetically.

Right-click on a banned tag to edit its text.

You can also choose to treat groups as whitelists, in which case all other tags are removed.

### Subsets
A tag is considered a subset if all its words also appear in another, longer tag.

Example: `bamboo`, `forest`, `bamboo forest` becomes `bamboo forest` only.<br>
`bamboo` and `forest` are removed because they are subsets of `bamboo forest`.

It also applies to combined tags. For example:<br>
When `black pants` and `denim pants` were combined into `black denim pants`, and another `black pants` tag is added to the caption, the new tag is considered a subset of `black denim pants` and is consequently removed.

The order of words doesn't matter. In the example above, `denim black` would also be removed.

### Tag Implications
Tagging models often output multiple tags describing the same aspect at different levels. When there are specific tags, the general tags might be unnecessary and only strain the token budget.
While the subset filter removes many of them, it won't catch tags with different wording.

Example: `ocarina` (specific) implies `instrument` (general)<br>
`instrument` could be removed whenever `ocarina` exists in the caption.

The databases of Danbooru and e621 contain implied tags. You can download these lists and load them in qapyq. When enabled in the rules settings, it will remove implications (consequent tags) when a certain other tag (antecedent tag) exists.<br>
Transitive implications are also removed: `A → B → C` removes C even when A only implies B, but then B implies C.

- I've prepared the Danbooru implications here: https://gist.github.com/FennelFetish/1925d036e548de7fc2e5babaebd5ff24#file-danbooru_tag_implications_2026-05-23-csv
- Download e621 tag implications here: https://e621.net/db_export/

Place the CSV files into the `qapyq/user/tag-implications/` folder. The folder is empty by default and enabling "Remove Implications" in the Caption Window will do nothing.

You can also create your own files inside that folder (or subfolders). Just make sure to add a header with the column names as the first line: `antecedent_name,consequent_name`

### Sorting
If sorting is enabled, tags will follow the order as defined in the groups - from top to bottom and from left to right.<br>
Only tags from groups are sorted by default. The sorting is stable, so non-group tags stay in their original order.

You can choose to sort the non-group tags as well, which is helpful in Multi-Edit mode with many tags. All non-group tags will still come after the group-tags, but similar tags (with the same words) are placed next to each other (or close to each other when forks/cycles exist).

### Sorting of Prefix and Suffix
The prefix and suffix are only added to the caption if they don't already exist inside the caption.

If a prefix or suffix already exists, it is sorted to the front or to the back instead (if sorting is enabled). This also applies if the prefix or suffix consists of multiple tags.

### Auto Apply Rules
With `Auto Apply` enabled (next to the "Apply Rules" button), the rules are automatically applied when:
* A different image is selected
* Tags are inserted
* Groups are edited
* Caption is generated

Clicking the `Reload` button will restore the original caption.

### Save and Load Rules
Access save and load options via the burger menu in the bottom left corner of the Caption Window.<br>
The current set of rules can also be saved as the defaults. When chosen, these default rules are automatically loaded when qapyq starts or a new tab is opened.

The rules used for new tabs can also be set to `From previous Tab`. In that case, the default rules are still used when first opening the Caption Window, but new tabs will use the same rules as the previous tab.

Note that the tabs each have their own state. Making changes to the rules in one tab will NOT affect the other tab. Be careful when saving and overwriting rules. I recommend backing up the rules from time to time.

When saving, all the current rules and groups are written into a `.json` file.

These rule sets can be loaded here in the Caption Window. Or loaded in the Batch Window (Rules tab) and applied to all files.

### Refined Preview
In the same menu as the save and load options, there is a checkbox called `Show refined preview`. When enabled, another text field appears above the bubbles. This will show the current caption text with the current rules applied.

Apart for previewing the rules, this is also useful for checking captions without having "Auto Apply" enabled. There's less clutter after the banned tags are removed and similar tags are combined, and with sorting enabled it is much easier to see what is missing and what is wrong.

When you hover the mouse over a tag in the preview, the associated tags are highlighted in the text and bubbles. This helps with finding the separate parts of a combined tag.

`Left click` to select the first associated tag in the caption text.<br>
`Middle click` to remove all associated tags.


## Groups
The groups serve multiple purposes:
* When rules are applied, they
  - define the sorting order of tags.
  - define which tags are mutually exclusive.
  - define which tags are combined into one.
* They define the color used for text highlighting.
* And they may define custom thresholds for tag generation.
* Click on a group-tag to quickly toggle tags in the caption.

As a help for building groups, you can auto-generate tags and then use the list of tags in the Stats Window. There, you can right-click on a tag and add it to a group.

### Group-Tags
Add tags to groups by either:
* Dragging a bubble into a group.
* Or by clicking the `Add Tag` button after putting the text cursor on the respective tag.

Edit the text of an existing group-tag by right-clicking on it.

To remove a tag from a group, drag it into one of the two trash bins below the groups.<br/>
Alternatively, when renaming a tag to an empty name, the tag is also removed from the group.

Reorder tags inside a group or move them between groups by dragging them around.

### Group Settings
Add a new group by pressing the `Add Group` button below the groups.<br>
Each group has a menu on the far right side with options to remove the group, or to create a new group above the current group.

You can reorder the groups themselves by using the drag handle on the far left of each group and dragging it to its new place.

The group's name is only used for display and organizing.<br>
Change the group's color by clicking on the colored rectangle next to the name.

### Mutually Exclusive
When "Mutually Exclusive" is enabled, only one of the group-tags can be present in the caption. The are 3 modes besides `Disabled`. This rule is applied before sorting, meaning:
- `Keep Last` will keep the last tag that occurs in the caption.
  - This will be the tag which was most recently added.
- `Keep First` will keep the first tag that occurs in the caption.
  - For generated tags, this will be the one with the highest confidence score.
- `Priority` ignores the tag order in the caption and instead uses the order inside the group to create a priority order.
  - The latest tag of the group will be kept.

When `Keep Last` is used together with `Auto Apply` enabled, this effectively becomes a switch where a previous tag is replaced by the newly selected tag. This is useful for correcting colors for example.<br>
Group with tags: `blue eyes`, `green eyes`, `brown eyes`, Mutually Exclusive: `Keep Last`<br>
When the caption is `green eyes` and you click on `brown eyes`, `green eyes` is removed and it will keep only the last one: `brown eyes`

Changing the value of "Mutually Exclusive" only works with mouse clicks. The mouse wheel was disabled to prevent accidental changes to the value when scrolling the panel.

### Combine Tags
When "Combine Tags" is enabled, it will try to merge the tags of the group into one tag. This rule is applied after sorting, so the order inside the group defines the order of words in the resulting tag (when sorting is enabled).

It will only combine tags that have the same last word(s). A preview next to the checkbox shows to which words this applies.

Example:<br>
Group with tags: `black pants`, `denim pants`, `short hair`, `blue hair`, `hair bun`, Combine Tags: enabled<br>
Original caption: `blue hair`, `hair bun`, `denim pants`, `striped pants`, `black pants`, `short hair`<br>
Result: `black denim pants`, `short blue hair`, `hair bun`, `striped pants`

Note how `striped pants` was not included in the resulting tag because it is not part of the group.<br>
`hair bun` was not included because the last word is different.

### Tag Generation Overrides
Each group can define a separate threshold for generating tags. This threshold will be used for all tags which are part of the group, if the model recognizes them.

Use a low threshold with "Only Best Match" when you always want to generate the best matching composition tag (full body, cowboy shot, etc.), for example. Or lower the threshold to make your dataset's core concepts more likely to appear, without affecting the accuracy of other tags.

The UI elements are hidden by default. To enable them, click the `☰`-menu next to the "Add Group" button and select "Show Tag Generation Overrides". Each group will then show an additional row of controls below its name.
The mouse wheel is disabled to prevent accidental changes when scrolling the panel.

These overrides are included when saving a caption rules preset. In the Model Settings Window (Tags tab) you can set the path to a saved preset so it uses the settings when generating tags. The "Generate" tab in the Caption Window can use the settings from the groups directly.<br/>
When loading a tagging model, the recognized tags and thresholds are logged to the console.

### Wildcards
Wildcards are lists of words that can be added to group-tags, acting like a shortcut for adding multiple tags at once. A good example would be color: I have many groups for colored clothing. Adding all the colors to each type of clothing is a hassle and it uses a lot of space.

Instead, a wildcard can be defined:<br>
`color: dark, bright, light, yellow, orange, red, purple, pink, blue, aqua, green, silver, gold, beige, brown, grey, black, white, two-tone, multicolored`

When used in group-tags like `{{color}} shirt`, the wildcard variable will expand to all defined values and the group will act as if containing all tags for `blue shirt`, `red shirt`, `black shirt` etc.

Clicking a group-tag with wildcards will open a menu with a list of expanded values. Clicking one of these entries will do the same as clicking any group-tag: Toggle the tag in the caption text. Multiple wildcards can be used in the same group-tag, but beware of combinatorial explosion.

Wildcards are saved as part of the rules preset. To edit the wildcards, press the `Wildcards...` button below the groups.

### Filter
When you have lots of groups, you can hide some of them using the filter below the groups. This text field accepts [regex](https://regex101.com/) and the pattern is matched against the group's name and all group-tags by default. To search for multiple words, enter the text like `search1|search2` (no spaces).

When the groups are filtered, the colored text highlighting will be restricted to only the visible groups by default. This helps with finding certain tags inside the text, especially in Multi-Edit mode with many tags.

Click on the menu button to the left to show filter options. You can select to only filter by group names, or to always keep the full highlighting.

This filter also affects the captions in the Gallery. When enabled, filtering the groups in the Caption Window also defines which tags are shown in the Gallery.<br>
See [Captions in Gallery](https://github.com/FennelFetish/qapyq/wiki/User-Guide#captions-in-gallery).


## Conditional Rules

The conditionals allow to execute actions on the tags if some conditions are met.<br>
Set the separator to `.` to process sentences instead.<br>
Set the separator to something like `@@@` (any string that won't occur in the captions), to process the whole caption text without splitting.

The rules consist of one or multiple conditions on the left, and one or multiple actions on the right. The conditions are evaluated using the defined expression, which defaults to `and`, meaning all conditions must be met.<br>
When the result of the expression is true, all actions are executed.

The conditions all capture the value they're matching, which then can be referenced in actions (optional). The letter in front of the condition shows the variable name. It is used as `{{A}}`, `{{B}}`, etc.

The condition letters and the expression will preview the state for the current caption. Green means it evaluates to true. Red means false.

Conditions and actions that take a list of words as parameters will accept multiple words such as `blue sky`. They will check if the words are really single words surrounded by whitespace, thus `deep blue sky` would match, but `deepblue sky` wouldn't. It's not a substring search.

### Sidechain (Output Only)
This checkbox below the conditional rules will enable sidechain mode.

When enabled, the input text is cleared and replaced by the output of conditional rules.<br>
All conditions evaluate the original text, but actions (adding tags) create a fresh output instead.<br>

This is useful for flagging errors or contradictions in auto-generated captions for manual inspection. Save the output under a separate key to keep the original intact, then use the Stats Window to filter the files.

For example:
- Add a `length`-tag when the resulting caption is exceptionally short or long
- Add `text` when the caption mentions `watermark, text, name, word, tag, website, url`, or contains the `"` character
- Add `think` when the text contains `<` or `>` (to catch cpations where the `</think>` block wasn't correctly removed)
- Add `lighting` when the word `skin` is present in the tags (to catch `yellow skin, red skin, blue skin` etc. resulting from colored light)

The sidechain output is always joined with comma. This means you can change the separator to process sentences or the whole text, but the resulting tags are separated by `, `.

After creating and saving a rule preset, you can use [cascade templates](https://github.com/FennelFetish/qapyq/wiki/User-Guide-%E2%80%90-Captioning#cascading-updates) to automatically update the flags. They will re-check the values whenever you generate or edit a caption:
- Template for `tags.check` = `{{tags.tags#rules:/path/to/rules.json}}`

Or for checking both, tags and captions:
- `{{tags.tags#rules:/path/to/tag-rules.json#add:[captions.caption#lower#rules:/path/to/caption-rules.json]}}`


### Conditions
Most parameters takes a comma-separated list of tags or words. The separator is always `,` and independent from the caption separator.<br>
Some parameters expect an integer number.

The parameters marked with "🟉" will not strip spaces, so you may want to write it like this: `str1,str2,str3` (no spaces)

| Condition | Parameters | True if | Captures |
| --------- | ---------- | ----------- | -------- |
| All tags present | List of tags | All defined tags are present in the caption. | List of present tags in the same order as in the caption. |
| Any tags present | List of tags | At least one tag is present in the caption. | The first present tag. |
| Some tags present | List of tags,<br>min count,<br>max count | The number of present tags lies between min and max (inclusive). | List of present tags in the same order as in the caption. |
| Any words present | List of words | Any word(s) are present in any tag. | The first present word(s). |
| Any strings present | List of strings 🟉 | Any string is present in any tag. | The first tag that contains any string. |
| All tag lengths between | min length,<br>max length | Length of all tags lies between min and max (inclusive). | The minimum and maximum length across all tags. |
| Any tag contains regex | Regex pattern 🟉 | Any tag contains the regex pattern (ignores case).<br>Use `^` to anchor the pattern to the start of a tag. | Matched groups in the first tag which contains the pattern. |

### Actions
The parameters take a comma-separated list of tags or words. The separator is always `,` and independent from the caption separator.

The parameters marked with "🟉" will not strip spaces, so you may want to write it like this: `tag1,tag2,tag3` (no spaces)

| Action | Parameters | Description |
| ------ | ---------- | ----------- |
| Add tags | List of tags | Appends the tags to the caption. |
| Remove tags | List of tags | Removes the tags from the caption. |
| Remove tags containing | List of strings 🟉 | Removes tags which contain any of the strings. |
| Replace tags | List of search tags,<br>List of replacement tags 🟉 | Replaces the first search tag with the first replacement tag. The second with the second, etc.<br>If one parameter has more elements than the other, it will be truncated. |
| Replace words | List of search words,<br>List of replacement words 🟉 | Replaces the first search word(s) with the first replacement word(s). The second with the second, etc.<br>If one parameter has more elements than the other, it will be truncated. |
| Replace last words | List of search words,<br>List of replacement words 🟉 | Like "Replace words", but only replaces words when the search words are at the very end of a tag. |
| Replace strings | List of search strings 🟉,<br>List of replacement strings 🟉 | Simple string replacement without check for whitespaces. Replaces the first search string with the first replacement string. The second with the second, etc.<br>If one parameter has more elements than the other, it will be truncated. |

### Expression
The default expression is `and`, which means that all conditions are AND-ed together: They all must be true.<br>
When you set the expression to `or`, the conditions will be OR-ed together: At least one condition must be true.

The expression can also be written more explicitly, using the conditions' letters. Basic logic operators are supported. Examples:
| Expression | True |
| ---------- | ------- |
| `True` | The actions are always executed. |
| `A` | When condition A is true. |
| `A and B` | When both conditions A and B are true. |
| `not A` | When A is false. |
| `A == B` | When both A and B are true, or both are false. |
| `A != B` | When A and B have different values. |
| `A.val == "tag"` | When the captured value of A equals "tag". |
| `A.val != B.val` | When A and B capture different values. |
| `A and (B or C)` | Can and should use parantheses. |
| `(not A) xor (B and C)` | I'm gonna stop writing it out. |

Conditions that evaluate to false will not capture a value. When such a variable is used in parameters for an action, it will be empty, even when the whole expression evaluates to true.

### Variables
Captured values from the conditions can be referenced in parameters for the actions using variables.

For example, the following rule will replace `boots, black footwear` with `black boots`:<br>
Condition A - `Any tags present`: `shoes, sneakers, high heels, boots, sandals`<br>
Condition B - `Any words present`: `footwear`<br>
Action - `Replace words`: `footwear` → `{{A}}`

And here, it will combine the two tags `sitting, on chair` to `sitting on chair`:<br>
Condition A - `Any tags present`: `on chair, on couch, on floor`<br>
Condition B - `All tags present`: `sitting`<br>
Action - `Replace tags`: `{{A}}` → `sitting {{A}}`

If multiple values are captured, they can be accessed like:
| Notation | Value |
| -------- | ----- |
| `{{A}}`  | First value |
| `{{A.last}}` | Last value |
| `{{A.1}}` | Value at index 1 (second value) |
| `{{A.all}}` | All values joined by the caption separator |


# Multi-Edit Mode
When multiple images are selected in the Gallery, the Caption Window will automatically switch to Multi-Edit mode.<br>
How to select images in the Gallery: [Image Selection](https://github.com/FennelFetish/qapyq/wiki/User-Guide#image-selection)

At the bottom of the Caption Window there will be an additional toggle button showing the number of selected files. Click this button to toggle between Multi-Edit and Single-Edit mode without losing the image selection. Right-click that button to clear the selection and return to Single-Edit mode.

In Multi-Edit mode, all captions of the selected images are combined into one text. The bubbles and text highlighting will show bright colors for tags which appear in all files. Tags that are only partially present in a few files are shown in muted colors.

Each tag in the text remembers which files it belongs to.<br>
When you edit a tag, only the files which contain the original tag are changed.

When the text cursor is placed over a tag, or when the mouse hovers a bubble, the images that contain that tag are highlighted in the Gallery with beveled corners and colored background behind the filename.<br>
This highlighting shows which files would be affected if you edit a tag.

Adding a new tag will append it to all selected files.<br>
Removing a tag will remove it from all files that contain it.

Double-clicking a bubble will add the tag to all files where it is missing.<br>
This is also useful for copying tags from one image to another.

Right-clicking a bubble will open a menu for selecting images only with or without the tag.

Changing the order of tags is not 100% accurate, but a tag will be placed into the general region.

Saving the caption using the `Save` button or by pressing `Ctrl+S` will save each individual caption to the selected `.json` key or `.txt` file.<br>
Pressing the `Reload` button will reload each individual caption.

`Apply Rules` will apply the current rules to each individual caption, but the `Refined Preview` shows the effect of the rules on the combined Multi-Edit text. It is therefore not a preview of individual refined captions.

When the image selection is cleared and Multi-Edit mode exited without saving, the edited captions for each individual image are stored in memory.


## Splitting Tags
Splitting a tag by inserting a comma will add a new tag to all files which contained the original tag.<br>
The original tag is updated to the other half of the split.

The comma has to be inserted in the middle of a tag. If the comma is inserted at the beginning or the end (next to another comma), it will be detected as a completely new tag and appended to all files.

The tags can be edited normally afterwards and only the files which contained the original tag are affected. This way, new tags can be added to only the files that contain a certain other tag.

Example: Adding "long pants" to File 1 and 2 which contain "denim pants".<br>
File 1: `denim pants, black pants`<br>
File 2: `denim pants, black pants, short hair`<br>
File 3: `black pants, short hair`

Multi-Edit text: `denim pants, black pants, short hair`<br>
Split first tag: `denim, pants, black pants, short hair` (insert comma)<br>
Further editing: `denim pants, long pants, black pants, short hair`<br>

Results:<br>
File 1: `denim pants, long pants, black pants`<br>
File 2: `denim pants, long pants, black pants, short hair`<br>
File 3: `black pants, short hair` (unchanged)

<br>
Another way of splittig: Write into an existing tag at its start, then insert a comma to split it.

Example:<br>
File 1: `denim pants, black pants`<br>
File 2: `denim pants, black pants, short hair`<br>
File 3: `black pants, short hair`

Multi-Edit text: `denim pants, black pants, short hair`<br>
Edit first tag: `long pants denim pants, black pants, short hair`<br>
Split first tag: `long pants, denim pants, black pants, short hair` (insert comma)<br>

Results:<br>
File 1: `long pants, denim pants, black pants`<br>
File 2: `long pants, denim pants, black pants, short hair`<br>
File 3: `black pants, short hair` (unchanged)


## Merging Tags
You can merge two neighboring tags by removing the comma between them. The resulting tag will appear in the same files as the left AND right tag. It is added to the files of both tags if necessary.

When merging multiple tags for `... pants` for example, the resulting tag is present in all captions containing any `pants` tag. This is a quick method to ensure all pants are tagged the same way.

Before merging multiple tags, you may have to reorder the tags so they are next to each other.<br>
You can click on a bubble while holding `CTRL` to move it after the currently selected tag (where the text cursor is). CTRL-clicking multiple bubbles will place them next to each other and prepare them for merging.

Example: Change all pants to "long black denim pants".<br>
File 1: `denim pants, black pants`<br>
File 2: `long pants, blue pants`<br>
File 3: `pants, short hair`

Multi-Edit text: `denim pants, long pants, pants, black pants, blue pants, short hair`<br>
Merge tags: `denim pants long pants pants black pants blue pants, short hair` (remove commas)<br>
Editing: `long black denim pants, short hair`<br>

Results:<br>
File 1: `long black denim pants`<br>
File 2: `long black denim pants`<br>
File 3: `long black denim pants, short hair`

**Easier:** You can also just hold `Backspace` when the text cursor is inside the last tag to merge the tags after reordering. When characters are deleted, the tags are edited. And when a comma is deleted, two tags are merged.


## Pasting Text or Editing Selections
Whenever a change is made to the caption text in Multi-Edit mode, the difference is calculated and operations are performed to transform the old state into the new one.

When making changes to multiple tags at the same time, by for example pasting text into the middle or overwriting a long text selection, the update can become hard to predict. The state will be consistent, but without knowing the rules in-depth, you might not foresee which files are affected.

Additionally, splits and merges have additional checks and will only be used when the intent is clear (single commas are inserted or removed). Otherwise it will fall back to simply replacing/changing tags.

As general rules:
- Avoid editing text selections that span multiple tags.
- Avoid pasting text containing the separator into a text selection that spans multiple tags.
- Just be considerate whenever you add or remove commas.

When you want to change all files anyway, you can safely paste and edit whatever you want. Some tags might only be partially present after pasting, because they inherited from an existing tag. Double-click on the bubbles to ensure full presence.

## Tips for Multi-Edit Mode
When many images with automatically generated tags are selected, the amount of tags can be overwhelming. To get a better overview you can sort the tags:
1. In the Caption Window's burger menu in the bottom left corner, go to the `Apply Rules` submenu.
2. Unselect all rules but keep `Remove banned tags` and `Sort tags`.
3. After selecting images and entering Multi-Edit Mode, click the `Apply Rules` button.
   - This will apply the selected rules to the individual captions of all selected images.

This presumes you have created groups for sorting.

## Limitations
Focus mode and Multi-Edit mode make little sense together. So when the Focus tab is open, Multi-Edit mode is disabled to prevent adding focus tags to all files by accident.

The Generate tab prefers Single-Edit mode to provide a proper preview of the variables, and will switch modes when opened. It will always load the individual captions when using `{{current}}` or `{{refined}}`, and save individual captions, even if Multi-Edit mode was manually enabled and the preview shows the combined text.

Undoing changes with `Ctrl+Z` is disabled in Multi-Edit mode, as this would also need to restore the tag-file associations. Hooking this into Qt's undo/redo system appears to be a lot of work.<br>
Instead, I recommend saving often and using the reload button to jump back to previous states.


# Focus Mode
Instead of going image-by-image and tagging them completely, it can be much faster to go vertically, aspect-by-aspect. The Focus tab in the Caption Window provides mouse and keyboard controls for quickly editing tags in this way. As the name suggests, in this mode we're focusing on just a few tags, the keyboard shortcuts are easier to memorize and we can keep our eyes on the image.

The idea is to enter a few tags to focus on. For example, focus on the perspective using the tags `straight-on, three quarter view, from side, from behind` which are often missed by the tagging models. It will then display bubbles for these tags. When clicking a bubble, the tag will be appended to the current caption if it doesn't already exist.

Additionally, the bubbles show the keyboard shortcut for setting the tag. To enable them, press the `Enable Keyboard Shortcuts` button below. It will turn green. The keyboard shortcuts are disabled when another GUI element is selected, or when you press `Esc`.

You can also press `Ctrl+K` to toggle the keyboard shortcuts and switch from/to the caption text for writing. 

Up to 9 tags can be controlled using the numbers `1-9` on the keyboard.<br>
Press `Alt`+`1-9` or right-click on a bubble to remove a tag.<br>
Press `0` or click the `Unselect All` bubble to remove all focus tags from the current caption.

When `Mutually Exclusive` is enabled, setting a tag will remove all other focus tags from the caption.

Pressing `Enter` will save the current caption and load the next image.<br>
Use the left and right `Arrow keys` to navigate between images without saving the caption.<br>
When multiple images are selected, it will only navigate between those images.

While the focus mode is active, text highlighting will use muted colors for all other tags. Switch to another tab in the Caption Window to restore the colors without losing your focus tags.

## Auto Save Captions and Skip Images
When `Auto Save` is enabled, the current caption is saved each time you add or remove a tag through the focus tab.

To automatically load the next (selected) image after saving, you can click and enable the toggle button in the bottom right corner of the Caption Window. This is a fast way for editing lots of captions: Each key press will set a tag, save the caption and skip to the next image.

The title bar of the Main Window shows the current and total image number. Auto-skipping will not loop the images, so when the images stop changing, you know you're done. 


# Cascading Updates
The "Cascade Templates" tab in the Caption Window allows editing a template hierarchy for cascading updates.<br>
These work similar to Batch Apply, but they're automatic and resolve dependencies between templates: When you update a key in a JSON file, all templates that depend on this key are re-processed and updated as well.

For example, define a template `{{captions.caption#oneline}} {{tags.tags#join:tags.quality}}` for the text key,
and it will always update the .txt file whenever you update `captions.caption`, `tags.tags` or `tags.quality` in the JSON file.

Cascading updates are enabled by default but only effective when you define templates.<br>
Use the toggle button in the bottom right corner of the Caption Window to disable them. The Batch and Gallery windows have a separate toggle.<br>
When saving captions, it will log other affected keys to the console.

The "List" tab in the Caption Window does not cascade updates. It saves all values for the file as shown.

## Hierarchical Templates
The template editor shows a tab for each parent folder of the current file. Only writable folders are shown. The rightmost tab shows templates defined at the file level. Subfolders and files inherit the templates from parent folders. You can add overrides at each level.

- Define templates at a folder level to apply them to all files in that folder and subfolders.
  - The templates are stored in a `qapyq_cascade.json` file per folder.
- Define templates at the file level to override folder templates.
  - These templates are stored in the same JSON file as the file's captions.

This means each concept folder can define different output formats, text augmentations or dropouts - while common formats can be shared at the dataset folder level.

If a dependency cycle exists between templates, it will show an error and prevent saving.

When you edit templates and then select another file before saving the templates, it will cache them in memory - but only for folders. Templates defined at the file level are lost when switching files!

### Evaluate upstream templates to retrieve default values
Updates are only propagated downwards, but if a file is missing values for a variable, it will generate the value if an upstream template is available. Example:

- Template for key `tags.refined` = `{{tags.tags#rules:preset.json}}`
- Template for key `captions.final` = `{{captions.caption#lower#oneline}}`
- Template for key `text` = `{{captions.final}} {{tags.refined}}`

A change to `tags.tags` will propagate to downstream keys: `tags.refined` and `text`.<br>
`captions.final` however does not depend on the value of `tags.tags`, so it won't be regenerated.<br>
But if the value for `captions.final` is missing, it will use its template to generate the value based on `captions.caption`.

> [!NOTE]
> It will only save the downstream keys. In this case: `tags.refined` and `text`<br>
> **The generated value for the upstream template of `captions.final` is used for `text`, but not saved to the JSON file.**

If `captions.caption` is also missing, the value for `captions.final` will be blank in `text`. When you later also set `captions.caption`, the change will also update `caption.final` and `text`.

### Use upstream templates to define folder defaults
This allows to set default values at a folder level. Example:
- Template for key `tags.class` = `horse`
  - Note: No variables required. This means the `tags.class` key is never automatically created for files since the template doesn't have dependencies.
- Template for key `text` = `{{tags.class}}, {{tags.tags}}`

Here, it will use the folder's default class to generate the text.<br>
Set a value `tags.class`=`zebra` normally for a file, and that file will use `zebra` instead of the folder's default `horse`.

### Show defined templates in Stats Window
The "JSON Keys" tab in the Stats Window also shows templates defined at the file level. The keys are prefixed with `cascade.`.

The "Folders" tab has a column "Cascade" which shows the number of templates defined at a folder level.

### Sync after updating templates
After defining cascade templates, you can use Batch Apply to sync the text files with the new templates. For that, just rewrite the same value to a key that is at the top of the template hierarchy.

E.g. apply the template `{{tags.tags}}` to the destination [tags.tags].<br>
This will trigger cascading updates for that overridden key and update dependent values as well.


# Batch Window
AI-assisted batch captioning consists of multiple steps:
1. Generate captions and/or tags.
   - This information is stored in `.json` files alongside the images, but separate from the final `.txt` file.
2. (optional) Further transform the entries in the `.json` file using rules or LLMs.
3. Save the final caption in a `.txt` file according to a template.


# Prompts and Conversations
Through prompts you can ask questions and give instructions to the vision models. You can also ask multiple questions that are sent sequentially and guide the AI towards more in-depth answers. Separate these prompts with a line starting with `---`:

```
Describe the image in detail.
---
What can be said about the soil condition and geology. How was this landscape formed?
--- final ---
Condense all this information into a detailed summary using prose without bullet points.
```

In above example, the name `final` is given to the last answer. The trailing dashes are optional. During batch processing, the answer is saved under this name and can be referenced later using the `{{captions.final}}` variable.
If no name is specified, the default name (default storage key) is used. When there are duplicate names, an increasing counter is appended.

With correct syntax, the separator line is displayed as bold text.

## Ignore answers
If the name starts with a `?`, the answer is still part of the conversation, but it's excluded from the output:

```
--- ?
What is the meaning of this image?
--- ? not-saved
What does the subject represent?
---
Summarize your answers.
```

In this example, only the summary is displayed and saved to the `.json` file.

## Multiple conversations
When prompts are separated by `---`, they will be sent in one conversation and the model will remember previous messages.
To start a new conversation with a clean history, use `===` instead:

```
Describe the image in detail.
=== funny
Describe the image using funny language.
```

As shown in this example, these prompts also can have names.

## Force start of answer (prefill)
You can force the model to begin its answer with your custom text or even put thoughts in its mind.<br>
For that, use `>>>` at the end of a prompt. All following lines are part of the prefill until a new prompt begins with `---` or `===`:

```
Describe the image in detail.
>>> Wow, this is such a
---
Summarize your last answer.
>>> <think>I should only write a single sentence in all CAPS.</think>
```

Prefill is currently only supported in the llama.cpp backend with GGUF models.<br>
Note that it can deteriorate the output quality if the text doesn't align with the prompt.


# Templates
In the Caption and Batch Window, you can define prompt and save formats using templates. Contents from the `.json` or `.txt` file can be referenced with these variables:

| Variable | Replaced with |
| -------- | -------- |
| `{{captions.X}}` | Caption that was stored with name `X` |
| `{{prompts.X}}` | Prompt that was used to generate caption `X` |
| `{{tags.X}}` | Tags that were stored with name `X` |
| `{{text}}` | Text from .txt file |
| `{{current}}` | Caption Window only: Current text from text field |
| `{{refined}}` | Caption Window only: Current text with rules applied |
| `{{path}}` | Full path of the image |
| `{{path.ext}}` | Full path of the image with extension |
| `{{name}}` | File name of the image |
| `{{name.ext}}` | File name of the image with extension |
| `{{ext}}` | File extension of the image |
| `{{folder}}` | Folder name of the image |
| `{{folder-1}}` | Parent folder 1 (or 2, 3...) |
| `{{folder:/home}}` | Folder hierarchy from `/home` to the image |
| `{{date}}` | Date yyyymmdd |
| `{{time}}` | Time hhmmss |
| `{{static:text}}` | Returns the entered `text` for further processing with functions, e.g. shuffle.
| `{{coinflip}}` | Randomly returns 0 or 1 with a 50/50 chance by default. Takes arguments:<br>`{{coinflip:TrueText:FalseText:chance}}`, where `chance` is an integer.<br>The chance for "TrueText" to appear is `1 / chance`.
| `{{load:name}}` | Returns the value that was previously stored with the `#store:name` function.

Variables are highlighted in different colors, and the preview shows the replacement text in the same color.

## Functions
You can transform the values of variables by calling functions on them. The functions have a name and they may take arguments. To apply a function, write `#` after the variable name, followed by the function name. Function arguments are separated by `:`.

To use a literal `#`, `:` or `}` in arguments, escape it with a backslash: `\#`, `\:`, `\}`<br>
To use a line break inside an argument, you can use `\n` or insert an actual newline.

### String Functions
| Function | Arguments and Defaults | Description |
| -------- | --------- | ----------- |
| `#lower` |  | Converts to lowercase |
| `#upper` |  | Converts to uppercase |
| `#strip` |  | Removes whitespace like space and newlines from the beginning and the end. |
| `#oneline` | `separator` = ` `  | Removes all line separators and condenses the value to one line, joined by `separator`. |
| `#default` | `text` | Returns `text` when the value is empty. |
| `#defaultvar` | `variable` | Returns the value of `variable` when the input value is empty. |
| `#replace` | `search text`, `replacement`,<br>`count` = `-1` | Replaces the first `count` occurences of `search text` with `replacement`.<br>Replaces all occurences when `count` is `-1`.<br>The replacement string can be empty. Does not support regex. |
| `#replacevar` | `search text`, `variable`,<br>`count` = `-1` | Replaces the first `count` occurences of `search text` with another `variable`.<br>Example: `{{captions.caption#replacevar:car:tags.car_model:1}}` |
| `#join` | `variable`,<br>`separator` = `, ` | Appends `separator` and another `variable` to the value, if the variable is not empty.<br>Equivalent to `#append:[variable]` (with subexpression)<br>Example: `{{tags.tags#join:tags.quality:, }}` |
| `#append` | `text`,<br>`separator` = `, ` | Appends `separator` and `text` to the value, if the text is not empty. |
| `#prepend` | `text`,<br>`separator` = `, ` | Prepends `text` and `separator` at the front of the value, if the text is not empty. |
| `#noprefix` | `prefixes` = `A ,a ,An ,an ,The ,the ` | Removes the specified `prefixes` at the beginning of the value. Takes a comma-seaparated list of prefixes, case-sensitive. |
| `#ifcontains` | `search text`,<br>`true text`=`""`,<br>`false text`=`""` | Checks if the value contains `search text` and returns `true text` if it does, `false text` otherwise. |
| `#store` | `name` | Stores the current value as `name` and returns an empty text instead.<br>The stored value can later be loaded multiple times with `{{load:name}}` (only in the same template). |
| `#rules` | `path` | Loads a rules preset from `path` and transforms the value accordingly.<br>`path` can be relative to the `path_export` setting in the config, and the `.json` extension can be omitted.<br>The rules processor is cached globally and reloaded when the modification time of the preset file changes. |

### List Functions
| Function | Arguments and Defaults | Description |
| -------- | --------- | ----------- |
| `#first` | `count` = `1`, `separator` = `, ` | Splits the value by `separator` and returns the first `count` elements. |
| `#drop` | `count` = `1`, `separator` = `, ` | Splits the value by `separator` and removes the last `count` elements. |
| `#shuffle` | `separator` = `, ` | Splits the value by `separator` and randomizes the order. |
| `#shufflekeep` | `count` = `1`, `separator` = `, ` | Splits the value by `separator` and randomizes the order, while keeping `count` elements at the beginning. |
| `#reverse` | `separator` = `, ` | Splits the value by `separator` and reverses the order. |

### Set Functions
| Function | Arguments and Defaults | Description |
| -------- | --------- | ----------- |
| `#add` | `tags`,<br>`separator` = `, ` | Adds `tags` to the value (skips duplicates that already exist).<br>Splits both, `tags` and the value by `separator`. |
| `#addvar` | `variable`,<br>`separator` = `, `,<br>`variable separator` = `,.:;` | Adds the tags of `variable` to the value (skips duplicates that already exist).<br>Splits the value by `separator` and splits the other `variable` by all characters in `variable separator`. |
| `#subtract` | `tags`,<br>`separator` = `, ` | Removes `tags` from the value.<br>Splits both, `tags` and the value by `separator`. |
| `#subtractvar` | `variable`,<br>`separator` = `, `,<br>`variable separator` = `,.:;` | Removes the tags of `variable` from the value.<br>Splits the value by `separator` and splits the other `variable` by all characters in `variable separator`. |
| `#nodup` | `separator` = `, ` | Splits the value by `separator` and removes duplicate elements. |
| `#nosubsets` | `variable`,<br>`separator` = `, `,<br>`variable separator` = `,.:;`,<br>`word separator` = ` -` | Removes elements from the value for which all words exist in any element of `variable`.<br>Splits the value by `separator` and splits the other `variable` by all characters in `variable separator`.<br>Ignores case. To make words, it splits all elements by all characters in `word separator`.<br>Example: `{{tags.refined#nosubsets:captions.caption}}` will remove tags that exist in the caption. |


### Examples
`{{captions.caption#lower}}`<br>
This will convert the caption to lowercase.

`{{tags.tags#shufflekeep:3}}`<br>
This will randomize the order of tags while keeping the first 3 tags at the beginning. It uses `, ` as the separator by default.
<br>

You can chain multiple functions: `{{captions.caption#lower#replace:,:#shufflekeep:1:. }}`<br>
This will convert the caption to lowercase, remove all commas and shuffle the sentences while keeping the first sentence at the beginning.

`{{tags.tags#shuffle#first}}`<br>
This will return a random tag.


## Sub-Expressions
With sub-expressions you can evaluate a variable and use the result as an argument to another variable or function.<br>
They are enclosed in `[` and `]`. To use a literal `[` or `]` in a text or argument, escape it with a backslash: `\[`, `\]`

Functions inside a sub-expression only affect the value of the sub-expression.

A sub-expression can appear anywhere inside a `{{...}}` tag, but when it does, it must be the only element of an argument (only surrounded by whitespace but no text left or right).
- Dynamic arguments:
  - `{{tags.class#append: [tags.refined#shuffle] }}`
  - `{{tags.refined#shuffle#store:shuffled}} {{tags.class#append: [load:shuffled] }}`
- Dynamic functions:
  - `{{tags.tags# [static:shuffle,reverse#shuffle#first] }}`<br>(Randomly choose between the `shuffle` or `reverse` function)
  - `{{tags.tags# [tags.func] : [tags.func-arg] }}`<br>(Function and argument defined in .json)
- Dynamic variables:
  - `{{ [static:tags.tags,captions.caption#shuffle#first] }}`<br>(Randomly choose between `tags.tags` or `captions.caption`)
  - `{{ [tags.var] # [tags.func] }}`<br>(Variable and function defined in .json)

Sub-expressions can be nested:<br>
`{{tags.class#append: [tags.refined# [static:shuffle,reverse#shuffle#first] ] }}`