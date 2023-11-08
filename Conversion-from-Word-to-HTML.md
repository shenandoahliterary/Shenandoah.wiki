Use Pandoc:

`pandoc -s "Fiction-Swamy-Tender--READY FOR WEB.docx" --wrap=none -t markdown -o swamy-tender.html`

Files should be .docx prior to conversion.

Can use the following Bash script to convert all .docx files in a directory to HTML:

```
#!/bin/bash
echo Converting docx to md with pandoc
echo "Script executed from ${PWD}"
# get list of docx files
find . -iname "*.docx" | while read file
do
  echo "converting $file ..."
  pandoc -s "$file" --wrap=none -t markdown -o "$file.html"
done
```