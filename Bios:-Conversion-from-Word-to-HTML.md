The biographical information about each user is stored in WP's user database. 

HTML markup can be added to these fields. Many bios will have publication info that needs to be italicized. 

Use pandoc to convert contributor notes in a docx file to HTML. Convert the entire contributor's file, and then copy/paste each bio into the respective user profile field in WP. (This should be a way to automate the uploading of this information into the user DB. I tried the 'import user from CSV' plugin using the 'description' field, but it didn't work. Another plugin or a custom function should make this process more efficient.)

```
pandoc "2-Contributors Notes--copyedited.docx" -t html -o contributors.html
```

## Adding bios to WP
The bio file is in the Ready for Web folder. It's a docx file. Convert that to HTML via pandoc. Then copy/paste each bio into the respective user account on the site. On WP, go to Users > All Users and then navigate to the user and select 'edit'. In the user edit page is a large box at the bottom for biographical info. Paste the bio into the box and click update user. 


Be sure that the pandoc retained the em tags for italicizing the titles of literary works and the strong tags around the author's names. Once you have uploaded the bios, then you should see the bio appear on the list of contributors page and underneath their works on the site.