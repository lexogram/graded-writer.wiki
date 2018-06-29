The application needs to support the basic features of a word processor:

1. Selection
2. Changing insertion point with the arrow keys
3. Deletion
4. Cut and paste
5. Insertion and deletion

These last three actions are applied to the visible text, but they affect the invisible HTML tags. When a chunk of text that straddles tags is copied, the appropriate opening and closing tags must be added to the clipboard text. When text is pasted across tags, duplicate tags must be removed, and any elements that have been split will need to have the appropriate tags inserted.

Not only do the tags need to be correctly opened and closed, but new words that have been created by the operation need to be analyzed and coloured as required.

Each word is enclosed in a separate span, with a style property with the format `<span style="color:rgb(r, g, b)">_word_</span>`. Each space is also enclosed in a span, which has no properties.

## Model
The user sends keyboard events to the 
## Deleting
