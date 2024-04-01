Stanzas are automatically wrapped in p tags. However, the theme strips out the blank space between paragraphs. 

To ensure a blank space is inserted between stanzas, enter the following HTML in the WP post editor:

`<p class='stanza-break'>&nbsp;</p>`

Stanzas should not be indented. Stanzas are wrapped in p tags. To remove the indent:

`<p class="no-indent">`

If an extra line break appears on the web page when there should be single spaced lines, check for any spaces after the <br> tag. Remove the extra space, and the extra line break disappears. 

In some cases, when there needs to be a line break, the extra space that MS Word seems to put at the end of a line is helpful. (Is the extra space there because the author typed it or Word just added it? I don't know.) An extra space in Word at the end of a line will copy over to HTML as a line break when pasted into the WP classic editor.

## Arabic poetry

Copy/paste Arabic original into WP post, surround content with 

OBSOLETE: `<pre class="text-right">`

Bootstrap 5+ uses the following:

`<pre class="text-end">`