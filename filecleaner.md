A script to remove headers and footers, will remove x number of lines from the top and y number of lines from the bottom of all the files in a directory.

    $> python filecleaner.py -h
    usage: filecleaner.py [-h] path save topfile bottomfile

    Get all the pages from a file of links

    positional arguments:
      path        folder containing a raw files
      save        folder to put clean files
      topfile     number of lines to skip at the start of the file (header, nav, menu ...
      bottomfile  number of lines to skip at the bottom of the file (footer, nav, links ...

    optional arguments:
      -h, --help  show this help message and exit
