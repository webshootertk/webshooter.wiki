A script to remove headers and footers, will remove x number of lines from the top and y number of lines from the bottom of all the files in a directory.

    $> python filecleaner.py 
    usage: filecleaner.py [-h] path save topfile bottomfile

**path**: Directory files are in.    
**save**: Directory to save cleaned files in.    
**topfile**: Number of lines to remove from top of the file.    
**bottomfile**: Number of lines to remove from bottom of the file.    