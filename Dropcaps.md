Dropcaps are added to the first letter of every prose work.

To create a dropcap:

1. Go to the WP Dashboard -> Posts. Select the work you want to edit.
2. Add a <span> tag around the letter you want to display as a dropcap.
3. Add the class="dropcaps" to the span tag.

```
<span class="dropcaps">W</span>elcome to a museum of words instead of bones.
```
Note that the class name is plural: dropcap**s**.

The CSS stylesheet will add the dropcaps style to the letter. 

## Fixing weird spacing problems

Adding class="no-indent" to the p tag will usually solve the spacing problem, which is created because the paragraph is being indented. The indentation is triggered in works that have a heading or another paragraph immediately above the opening paragraph.