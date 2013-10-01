A script that will call [urlgatherer](https://github.com/aims-group/webshooter/wiki/urlgatherer), [filegatherer](https://github.com/aims-group/webshooter/wiki/filegatherer), 
[fileconverter](https://github.com/aims-group/webshooter/wiki/fileconverter), 
and then [imagegaterer](https://github.com/aims-group/webshooter/wiki/imagegatherer). 


    $> python webengine.py -h
    usage: webengine.py [-h] url

    get all content (html / images) from a wiki (site) and convert to markdown

    positional arguments:
      url         URL which to pull all the links out of

    optional arguments:
      -h, --help  show this help message and exit

Once this is completed you will have 3 directories.

    converted_files (containing all the markdown files)
    image_fiels     (containing all the image files)
    raw_files       (containing all the html files)

you will want to view a few of the files in converted_files to determine how many lines of the top and bottom are un needed. (old headers, menus, or footers) and then call [filetrimmer](https://github.com/aims-group/webshooter/wiki/filetrimmer)

    ?> python filetrimmer.py converted_files X Y

TODO: cleanup url and img paths.