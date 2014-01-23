a script that will wget a whole website

    python sitegatherer.py -h
    usage: sitegatherer.py [-h] url user passwd

    wget -r --wait=7 --random-wait --no-check-certificate --user=X --passwd=Y URL

    positional arguments:
      url         url of site
      user        username if required if not enter "na"
      passwd      password if required if not enter "na"

    optional arguments:
      -h, --help  show this help message and exit