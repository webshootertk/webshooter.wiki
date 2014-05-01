a script to remove headers and footers, will remove x number of lines from the top and y number of lines from the bottom of all the files in a directory.

    $> python file_cleaner.py -h
    usage: file_cleaner.py [-h] path save topfile bottomfile

    strips out all html, and removes X, Y lines from the top and bottom of the file.

    positional arguments:
      path        folder containing raw files
      save        folder to put clean files
      topfile     number of lines to remove from top of file
      bottomfile  number of lines to remove from teh bottom of file

    optional arguments:
      -h, --help  show this help message and exit