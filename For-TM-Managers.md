## For TM Managers

(This section not necessary to read unless you are managing a TM project)

If you are managing a group of TM editors for another translation project, it should be easy to emulate the guidelines outlined here or adapt them to your own methodology. The pre-process and post-process scripts will need to be adapted according to the markup data you want to include in your final TMs. If you are familiar with python script you should be able to adjust the scripts as needed in the repository, but contact Celso (celso.wilkinson@gmail.com) if you need help setting it up. 

Also, it is likely you will need to train TM editors and review their work. I would recommend having them read the standards and try the alignment themselves following the tutorial. Most likely, you will need to give them occasional reviews and/or feedback in order to confirm that they are suitably following the guidelines according to your expectations. For this I would recommend collecting their submitted alignments, exporting the alignment as a .tmx file, importing the alignment to a spreadsheet using MS Excel’s import feature, pasting that alignment into a googlesheet, and sharing it with the TM editor for review. From the googlesheet it will be easy to add comments and corrections to the adjacent columns to provide any needed feedback for their work. 

Here is the specific process I use for uploading to Googlesheets: 

1) Collect the three files alignment files from the TM editor by email. The alignment is exported with “Alignment” → “Export”. This will create three .xml files: source, target, and alignment. These three .xml files are preferable to the .tmx file because you will need all three files to import it to InterText with “Alignment” → “Import” in order to make your own corrections. 

Following this, a few changes will need to be done regular expression search-and-replaces. I recommend using a free text editor that allows for this (Notepad++ or Atom on PC; or Sublimetext on MacOS)

2) InterText uses a “|x|” marker for what it tags as &lt;s> “sentences” within &lt;p> “paragraphs.” We aren’t really using these tags, so these should be removed by searching for “|x| ” (including the single trailing space) and replacing with nothing. Now save the file.

3) Remove all the Tibetan segments from the file by turning on regular expressions and search for: 

>&lt;tuv xml:lang="bo">&lt;seg>.+&lt;/seg>&lt;/tuv>

Replace with nothing

4) Save a separate copy of the file with “saveas” and name the copy “-en-only.tmx”

5) Undo the search-and-replace from step (3), or open the original file saved at step (2). Now remove all the English segments from the file by turning on regular expressions and search for:

>&lt;tuv xml:lang="en">&lt;seg>.+&lt;/seg>&lt;/tuv>

6) Save a separate copy of the file with “saveas” and name the copy “-en-only.tmx”

7) Now you need to import the XML to MS Excel. Unfortunately I am not aware of a way to do XML imports with other open-source spreadsheets application. If you find a way please notify me. 
 
Import both to Excel
- A) View  → Add Developer Tab
- B) Developer →  Source
- C) Click "XML Maps"
- D) Select the Tibetan file (look for "all" file types)    
- E) Move <seg> element to first cell in column
- F) Right click on cell →  XML  →  Import  →  select the file again (look for all file types)
- G) "Add" and map the English files into the second column (Repeat C-F)

8) Copy and Paste to googlesheet to review/comment     