The other user guide describes how the separate tools work. In these tips here, I'll describe my current workflow for using the tools together. This is subjective and specific to a dataset with around 10k images. I'll flesh this out later.


# Grounding
Use existing tags as grounding by including them in prompts to a captioning model. This can improve the model's accuracy if the tags themselves are accurate. Editing tags is much faster than editing prose, and with grounding you can steer the VLM to include certain aspects in the caption.

Auto-generated tags should be cleaned up manually and then further refined using rules. See the next section on how to rapidly correct tags.

## Prompt Example
(I mask out watermarks after cropping, so I tell the VLM to ignore them.)

System prompt:
```
You are an assistant that describes scenes in detailed, vivid but concise and dense English prose. Write simple, clear sentences and avoid ambiguity.
No relative clauses. Don't use pronouns to refer to elements: Repeat the object names if needed.
No formatting, no bullet points. No fill words, no embellishment, no juxtaposition. Focus on the observable, no interpretations, no speculation.
Describe all elements while maintaining a logical flow from main subject to background: Start with the primary focal point, describe its details, then move to secondary elements in order of prominence.
Ignore text: No OCR. Ignore watermarks and logos.
The description is intended as caption for AI training.
```

Prompt:
```
Describe the image in detail. Begin your answer directly with the main subject without writing "The main subject", without "The image", etc.
Use the following list of Booru-tags as approximate reference:
-
{{tags.refined}}
-
If you disagree with the tags, do not mention any absence. Remember to write very concise and precise prose in full sentences. Avoid mistakes and repetitions.
```

# Correcting tags
Instead of going image-by-image, it can be much faster to go vertically, issue-by-issue.

## Finding wrong tags

### Exploration
1. Prepare rules and groups for colored highlighting. It just helps the eyes.
2. Open the Caption Window, place windows side by side.
   - Optionally enable "Auto Apply" for the rules. Just note that this will modify the caption.
3. Use the Slideshow Tool (with shuffling) to navigate through the images.

Eventually, you'll notice wrong tags. Write them down and make a list.
Often, the tagging model will do the same mistakes across images.

### Filtering
#### Plain wrong tags
Use the Stats Window, enter the tag in the filter box, select the tag from the table.<br>
This will list all images with that tag.

#### Mutual exclusive tags
Some tags (for example color, length, position) are sometimes mutually exclusive, meaning if one of them exists, the others should be removed.

You can either use Batch Rules and a group with "mutual exclusive" enabled and filter them automatically. Tags that appear earlier in the text have a higher confidence score, but the rules will keep the last tag because that works better for editing. To work around that, you could reverse the tags first using the Apply tab in the Batch Window and use `{{tags.tags#reversed}}` as the template, write it to a new key, refine that value with Batch Rules, and then reverse it again.

But often, when multiple tags appear, it means it was difficult for the model to distinguish them and I'd rather correct them manually.<br>
Use the Stats Window and select all these tags (hold CTRL). Select "List files with: Multiple" and it will display all images with more than one of the conflicting tags.


## Correcting tag-by-tag
1. Use the Stats Window to filter images with wrong tags.
2. Ensure the Caption Window is open.
   - Place it side by side with the Main Window.
3. In the Stats Window, use "With Files..." -> "Focus in New Tab".
   - This will open the listed files only and prepare the Focus tab in the Caption Window with your selected tags highlighted.
   - In the Focus tab:
     - Optionally enable "Mutual Exclusive" if only one of the tags should be kept.
     - Optionally enable "Auto Save".
     - Optionally enable auto skipping on save in the bottom right corner of the Caption Window.
4. Memorize the keyboard shortcuts for your focus tags.
   - Chenge the order if necessary.
5. Click "Enable Keyboard Shortcuts"
6. Keep your eyes on the image.
   - In this mode we're focusing on a specific aspect of the image.
7. Pressing the shortcut key will now:
   - Add the tag (if it doesn't exist)
     - When "Mutual Exclusive" is enabled, all other focus tags are removed.
     - Pressing `0` will remove all existing focus tags.
   - Auto save the tags.
   - Auto skip to the next image in that tab (filtered).
   - Skipping won't loop and will stop at the last image. When it doesn't go further, you're done.


# Training on Subsets
For training on only a filtered selection of images:

1. Filter your images using the Stats Window.
2. Open the filtered files in a new tab.
3. Use the "File" tab in the Batch Window.
   - Choose a target folder.
   - Mode: Create Symlinks
     - On Windows you'd have to enable permission for symlinks first, or use the Copy mode instead.
   - Verify the base path.
   - Include images, .txt captions and masks.

This will write folders into the target folder, reflecting the folder hierarchy in the original dataset,<br>but only including the filtered files as symlinks. The symlinks won't take extra space and modifications of the captions or masks in your original dataset are reflected in this subset (and vice versa!).

Load this folder in your training software.