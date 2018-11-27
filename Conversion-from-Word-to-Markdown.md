Use Pandoc:

`pandoc -s "Fiction-Swamy-Tender--READY FOR WEB.docx" --no-wrap -t markdown -o swamy-tender.md`

Files should be .docx prior to conversion.

Can use the following Bash script to convert all .docx files in a directory to markdown:

```
#!/bin/bash
echo Converting docx to md with pandoc
echo "Script executed from ${PWD}"
# get list of docx files
find . -iname "*.docx" | while read file
do
  echo "converting $file ..."
  pandoc -s "$file" --no-wrap -t markdown -o "$file.md"
done
```