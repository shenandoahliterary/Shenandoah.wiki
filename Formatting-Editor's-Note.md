The Editor's Note, like other prose pieces on Shen, should be single spaced. This is a bug that I keep on patching and for which I need to figure out a long-term solution. 

WP, by default, wants to put in those double spaces. I have a routine that handles that for WP posts but not for WP pages. There's a slight distinction in WP. So, to get around this I've been making a modification to the CSS stylesheet specifically for the Editor's Note. (I just forgot to document that, which is why I was puzzled again as to what was happening.) Eventually, I should add a routine to the functions.php that should handle this. Meanwhile, the fix that has to be done for each issue is to modify the CSS as follows for that specific page. (Each page/post in WP is referenced in the HTML with a specific ID. For this issue's editor's note, it's "post-519".) 

post-519 div.entry-content p {
margin-top: 0em;
margin-bottom: 0;
text-indent: 1.4em;
line-height: 1.4 !important;
}

.post-519 div.entry-content p:first-of-type {
text-indent: 0;
}

However, since there are some parts of the editor's note in this issue that are actually double-spaced, e.g., the students' comments. I had to create a new style class "force-double-space" that actually would add back in the double spacing around paragraphs.