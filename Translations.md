Translations may be either prose or poetry. Follow the conversion process for each type. 

The translations section usually has a prose introduction. 

In proofing translations, be sure to double-check the use of diacritics. 

In prose translations, the English version comes first followed by the original language text. Prior to the original language text is a heading:

```
<h1 class="entry-title translationTitle">title of work</h1>
<div class="workAuthorByline translatorByline">translator's name</div>
<p class="no-indent"><em>In the original [language]</em></p>
<p>&nbsp;</p>
```

Tag: translation, no-indent (when applicable)

custom field: translator_lastname

## Handling multiple translators for a single work

In some cases, a work is translated by two individuals working together as a team. The original translation template in PHP did not account for multiple authors. I need to adapt the multiple author coding to work on handling multiple translators. 

We're using a custom field in WP for translator_lastname to identify the translator in order to pull the bio for the bottom of the page. The relevant code of the theme is in template-parts/content-translation.php. 

An example of multiple authors is the comic Tunnel https://shenandoahliterary.org/692/tunnel/ 
For multiple author, the custom field is second_author. The code for handling multiple authors is found in template-parts/content.php
This should be pulled out into a function that can be called for any type of content rather than embedded directly in the content specific template. 


What does shenAleph_filter_add_bio() do? It seems to actually add the bio? But, it's looking for a custom field called add_bio. I'm not actually using that field for adding multiple authors. 
