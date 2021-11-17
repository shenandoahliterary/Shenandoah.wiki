Use pandoc to convert Word files to html, and then paste html into WP editor:

`pandoc "Nonfiction--To Love a Mosquito--READY FOR WEB.docx" -t html -o lovemosquito.html`

This command must be done from the command-line.

Pandoc can convert from DOX, but not from DOC. Any DOC file must be first saved as DOCX.

Open the resulting html file in a text editor, such as Atom or Visual Studio Code.