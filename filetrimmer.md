A script to remove headers and footers, will remove x number of lines from the top and y number of lines from the bottom of all the files in a directory.

    $> python filetrimmer.py -h
    usage: filetrimmer.py [-h] path topfile bottomfile

    Get all the pages from a file of links

    positional arguments:
      path        folder containing long markdown
      topfile     number of lines to remove from the top of the file (header, nav, menu ...
      bottomfile  number of lines to remove from the bottom of the file (footer, nav, links ...

    optional arguments:
      -h, --help  show this help message and exit
