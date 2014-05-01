a script to get all the urls off of a single page. Use case, the Title Index from a wiki, which lists all the pages of that wiki.


    $> python url_gatherer.py -h
    usage: url_gatherer.py [-h] url urlFile

    Get all links on a page and save to a file

    positional arguments:
      url         URL which to pull all the links out of
      urlFile     Name of the file to save the list of urls in

    optional arguments:
      -h, --help  show this help message and exit
