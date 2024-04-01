Stanzas are automatically wrapped in p tags. However, the theme strips out the blank space between paragraphs. 

To ensure a blank space is inserted between stanzas, enter the following HTML in the WP post editor:

`<p class='stanza-break'>&nbsp;</p>`

Stanzas should not be indented. Stanzas are wrapped in p tags. To remove the indent:

`<p class="no-indent">`

If an extra line break appears on the web page when there should be single spaced lines, check for any spaces after the <br> tag. Remove the extra space, and the extra line break disappears. 

## Arabic poetry

Copy/paste Arabic original into WP post, surround content with 

`<pre class="text-right">`