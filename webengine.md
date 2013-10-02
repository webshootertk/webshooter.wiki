a script that will gather, correct, and convert html (raw) files to markdown, as well as download all the original images.
    
    ?> python webengine.py -h
    usage: webengine.py [-h] url href src type

    get all content (html / images) from a wiki (site) and convert to markdown

    positional arguments:
      url         URL to site or wiki
      href        URL of the new site
      src         Path to the image directory
      type        "site" for full website or "wiki" for wiki Title Index page

    optional arguments:
      -h, --help  show this help message and exit

Once this is completed you will have 4 directories.

    raw_files       (original html files)
    html_files      (corrected html files)
    md_files        (new corrected markdown files)
    image_files     (original images)


this script is the driver for all the others:

* wiki `type=wiki`
  * [urlgatherer](https://github.com/aims-group/webshooter/wiki/urlgatherer) 
  * [filegatherer](https://github.com/aims-group/webshooter/wiki/filegatherer) 
* site `type=site`
  * [sitegatherer](https://github.com/aims-group/webshooter/wiki/sitegatherer)
* [filecorrector](https://github.com/aims-group/webshooter/wiki/filecorrector)
* [fileconverter](https://github.com/aims-group/webshooter/wiki/fileconverter) 
* [imagegaterer](https://github.com/aims-group/webshooter/wiki/imagegatherer)

you will want to view a few of the files in md_files to determine how many lines of the top and bottom are not needed. (old headers, menus, or footers) and then call [filetrimmer](https://github.com/aims-group/webshooter/wiki/filetrimmer)

    ?> python filetrimmer.py converted_files X Y