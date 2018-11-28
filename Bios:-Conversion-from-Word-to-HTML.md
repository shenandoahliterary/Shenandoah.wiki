The biographical information about each user is stored in WP's user database. 

HTML markup can be added to these fields. Many bios will have publication info that needs to be italicized. 

Use pandoc to convert contributor notes in a docx file to HTML. Convert the entire contributor's file, and then copy/paste each bio into the respective user profile field in WP. (This should be a way to automate the uploading of this information into the user DB. I tried the 'import user from CSV' plugin using the 'description' field, but it didn't work. Another plugin or a custom function should make this process more efficient.)

```
pandoc "2-Contributors Notes--copyedited.docx" -t html -o contributors.html
```

