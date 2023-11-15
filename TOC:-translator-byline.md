The following code adds the translator byline to the TOC:

` <?php
//add translator byline
$custom_fields = get_post_custom();

$my_custom_field = $custom_fields['translator_byline'];
echo "$my_custom_field[0]";

?>`