# Welcome to the GoTechnology.github.io wiki!

## New version releases:

### Follow these steps to update the docs site with a new version releases:

1. Create a folder in /v/ with the release number. Use underscores. E.g. /v/1_28
2. For regular releases (process for maintenance releases shown lower down the page) add in the .docx file, using the version number as the filename e.g. 1_28.docx
3. If you haven't created PDF and htm copies yet, the process is: Open in Word, click File > Export. That will create the PDF. For the htm, it's File > Save As and then from the format drop down choose "Web Page Filtered"
4. Go to Fogbugz and open the Known Issues shared filter. Click "More" (onthe right side of the screen) and "Export to CSV". Download and then move to your local gotechnology.github.io/src folder and replace the existing file.
5. In the src folder run the Convert.ps1 script
6. Go up to the root of your local gotechnology.github.io and add, commit and push 

### For maintenance releases:
1. Create a folder in /v/ with the release number. Use underscores. E.g. /v/1_28
2. Leave it blank.
3. Do the rest of the above steps.

## To change links that are above the version notes:
Edit your local gotechnology.github.io/src/top.txt file and then add, commit and push
