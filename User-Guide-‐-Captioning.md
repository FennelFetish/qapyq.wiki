# Caption Window

## Settings Tab
TBD

## Groups Tab
In the `Groups` tab, add tags to groups by either dragging a bubble into a group, or by clicking the "Add Caption" button after putting the text cursor on the respective tag.

Edit the text of an existing tag by right-clicking on it. Reorder tags inside a group or move them between groups by dragging them around.<br/>
To remove a tag from the group, drag it into the trash bin below the groups.<br/>
Alternatively, when renaming a tag to an empty name, the tag is also removed from the group.

Click on a tag inside a group to append it to the text.
Reorder existing tags by dragging the bubbles with the mouse.

When the save button is clicked, the current text is saved to a `.txt` file with the same name as the image, in the same folder.
Edited captions are kept in memory even when another image is selected. However, when another file or directory is loaded, changes are lost!

The Gallery Window shows little icons for the caption state:
- A white icon means that a `.txt` file exists.
- A red icon means that the caption was edited but hasn't been saved yet.
- With a green icon, the caption was edited and saved.


> [!NOTE]
> The caption is loaded from and saved to the `.txt` file directly,
> unlike the Batch Window that saves captions to a `.json` file instead.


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
In the Batch Window, you can define prompt and save formats using templates. Contents from the `.json` file can be referenced with these variables:

| Variable | Replaced with |
| -------- | -------- |
| `{{captions.X}}` | Caption that was stored with name `X` |
| `{{prompts.X}}` | Prompt that was used to generate caption `X` |
| `{{tags.X}}` | Tags that were stored with name `X` |
| `{{path}}` | Full path of the image |
| `{{name}}` | File name of the image |
| `{{folder}}` | Folder name of the image |

Variables are highlighted in different colors, and the preview shows the replacement text in the same color.