# wikitwitterbot

This twitter bot, once configured, periodically tweets the link to -- and a summary of -- random articles from wikipedia.

## Current features:

 - Does as the description says
 - Customisable delay between sending
 - A config file to do so!

## How to use:

There are two executable files in the directory: `main.py` and `tweet_once.py`.

### main.py

Running the command `python main.py` will repeatedly tweet random articles. The time delay is defined
in `config`. When run, it will tweet an article straight away and then wait, as opposed to waiting before
tweeting the first time.

### tweet_once.py

Running `python tweet_once.py` will tweet a random article _once_ and then exit. This is useful to use
with a cronjob or something like that.

## Credits

 - Original idea by Floydimus (owner of this repo. www.prismo.net)
 - Coded by j4cobgarby (https://github.com/j4cobgarby)

