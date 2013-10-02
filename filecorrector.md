a script that will change all the `href` and `src` in image and link tags.

    $> python filecorrector.py -h
    usage: filecorrector.py [-h] path save url img

    converts all the href and scr to point to full path / different location

    positional arguments:
      path        folder containing html (raw) files
      save        folder to put converted html files
      url         What is the full path / new url for page links
      img         What is the full path / new url for images

    optional arguments:
      -h, --help  show this help message and exit
