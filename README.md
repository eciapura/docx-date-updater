# docx-date-updater
docx-date-updater is a simple program that rewrites all outdated "Month Year" instances in a provided folder's Microsoft Word documents (.docx) text and replaces them with the current "month year" using the python-docx library. For instance, all instances of "September 2018" in text will change to the current month and date (for instance, "December 2026" at the time of this commit) of the system it is running on. It is useful for mass updating all Microsoft Word documents in a folder, which may come in handy for documentation such as monthly maintenance sheets, regulatory and accreditation paperwork that comes through steady monthly revisions, and other monthly forms that otherwise have boilerplate content. It is run through the command line for easy access and 

## How It Works
docx-date-updater primarily uses the python-docx library to access and edit your Word document(s) of choice and the built-in datetime and re modules that comes with Python to determine the current month year string and to substitute old month year strings respectively. Specifically, it iterates through each paragraph in a given document and from there searches for old month year instances ("September 2018"). When one such instance is found, it joins all text from the "runs" in a matched paragraph into a text string, substitutes with the current month year, and writes the updated text with the current month year into the first "run" of the paragraph while erasing any leftover, repeated text in remaining runs in the paragraph.

A "run" refers to a stretch of characters that share the same formatting such as italicization, font, boldface, color, etc. Because this is where the formatting is stored for characters in the documents, it is the feature where the program places the replaced text to conserve the formatting.

## How To Use

## Limitations
