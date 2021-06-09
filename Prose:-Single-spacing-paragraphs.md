By default, WP adds double spacing between paragraph. A filter (shenAleph_paragraph_spacing) in functions.php converts the prose to single spacing. This filter is only applied to certain categories: fiction, nonfiction, guest-nonfiction.

If a new category is added, the filter will not be applied by default. 

This filter shenAleph_paragraph_spacing is only found in the functions file? What triggers it? Definitely being triggered by a category name, but how?