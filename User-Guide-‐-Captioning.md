# Captions in Text Files vs JSON Files

The AI training software (OneTrainer, kohya scripts, etc.) usually expects captions for each image in a `.txt` file in the same folder and with the same name as the image.

One of qapyq's key concepts is saving the captions to intermediate `.json` files. These are structured text files that allow saving multiple captions and other data per image, acting like a small database for each image.

When trying out training with different sets of captions, the contents of the `.txt` files can quickly be replaced with entries from the `.json` files. The old captions are not lost, as they remain in the `.json` files.

Additionally, different captioning models might recognize different aspects on images. The `.json` files can store all versions, enabling us to inspect the differences. Afterwards, an LLM can summarize all captions into one, leveraging each model's strengths.

JSON files can be read and edited with any text editor.


# Caption Window

The Caption Window allows manual editing of captions. It works best with lists of comma-separated tags.

The current caption is shown in the text field in the bottom half of the window. Directly above it are the `bubbles`, which mirror the content from the text field and allow for fast deletion and reordering using the mouse (drag & drop).

The save button turns red when a caption is edited, indicating that the displayed text hasn't been saved yet.<br>
Edited captions are kept in memory even when another image is selected. However, **when a new file or directory is loaded, changes are lost!**

### Saving
When `Ctrl+S` is pressed while the Caption Window is focused, or the save button is clicked, the current text is saved either:
* To a `.txt` file with the same name as the image, in the same folder.
* Or a named entry in the `.json` file.

The destination can be selected in the Settings tab.

### Icons in Gallery
The Gallery Window shows little icons for the caption state:
* A white icon means that a `.txt` file exists.
* A red icon means that the caption was edited but hasn't been saved yet.
* With a green icon, the caption was edited and saved.


## Settings Tab

### Source and Destination
At the top, select where to load the captions from, and where to save them to (`.txt` or `.json` file).

For `.json` entries you also have to specify a name. The stored caption can later be referenced in templates using this name (e.g. `{{tags.name}}`).

### Rules
When clicking the `Apply Rules` button at the bottom of the window, it will apply the settings here to the current caption. The groups described in the next chapter are also part of the rules.

* Prefix is added in the front.
* Suffix is added at the end.
* Duplicate tags are removed (if selected).
* Banned tags are removed.
* Tags are sorted by groups.

#### Banned Tags
To add tags to the banned list, place the text cursor on the tag and click the `Ban` button.<br />
You can also drag bubbles into the text field.

#### Auto Apply Rules
With `Auto apply rules` enabled, the rules are automatically applied when:
* A different image is selected
* Tags are inserted
* Groups are edited
* Caption is generated

#### Save and Load Rules
When saving, all the current rules and groups are written into a `.json` file.

These rule sets can be loaded here in the Caption Window. Or loaded in the Batch Window (Rules tab) and applied to all files.


## Groups Tab
The groups serve two purposes:
* They define the sorting order of tags when rules are applied.
* Click on them to quickly add a tag to the caption.

Add tags to groups by either:
* Dragging a bubble into a group.
* Or by clicking the `Add Caption` button after putting the text cursor on the respective tag.

Edit the text of an existing group-tag by right-clicking on it.

Reorder tags inside a group or move them between groups by dragging them around.

To remove a tag from a group, drag it into one of the two trash bins below the groups.<br/>
Alternatively, when renaming a tag to an empty name, the tag is also removed from the group.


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

With correct syntax, separate prompts are displayed in different colors.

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
To start a new conversation, use `===` instead:

```
Describe the image in detail.
=== funny
Describe the image using funny language.
```

As shown in this example, these prompts also can have names.


# Templates
In the Batch Window, you can define prompt and save formats using templates. Contents from the `.json` or `.txt` file can be referenced with these variables:

| Variable | Replaced with |
| -------- | -------- |
| `{{captions.X}}` | Caption that was stored with name `X` |
| `{{prompts.X}}` | Prompt that was used to generate caption `X` |
| `{{tags.X}}` | Tags that were stored with name `X` |
| `{{text}}` | Text from .txt file |
| `{{path}}` | Full path of the image |
| `{{path.ext}}` | Full path of the image with extension |
| `{{name}}` | File name of the image |
| `{{name.ext}}` | File name of the image with extension |
| `{{folder}}` | Folder name of the image |
| `{{folder-1}}` | Parent folder 1 (or 2, 3...) |

Variables are highlighted in different colors, and the preview shows the replacement text in the same color.