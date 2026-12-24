# #ThankYouWikipedia

A bot that tweeted a random Wikipedia article, as a thank you to the people who write it.

<p>
  <a href="https://github.com/Floydimus02/Thank-You-Wikipedia/stargazers"><img src="https://img.shields.io/github/stars/Floydimus02/Thank-You-Wikipedia?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/Floydimus02/Thank-You-Wikipedia/forks"><img src="https://img.shields.io/github/forks/Floydimus02/Thank-You-Wikipedia?style=social" alt="GitHub forks"></a>
</p>

<p>
  <a href="https://github.com/Floydimus02/Thank-You-Wikipedia#status"><img src="https://img.shields.io/badge/Status-Discontinued-BDB2FF" alt="Status: Discontinued"></a>
  <a href="https://github.com/Floydimus02/Thank-You-Wikipedia#get-started"><img src="https://img.shields.io/badge/Runs%20on-Python-FFC6FF" alt="Runs on Python"></a>
  <a href="https://www.gnu.org/licenses/agpl-3.0.html"><img src="https://img.shields.io/badge/Licence-AGPL--3.0-9BF6FF" alt="Licence: AGPL-3.0"></a>
  <a href="https://github.com/Floydimus02/Thank-You-Wikipedia"><img src="https://img.shields.io/badge/Free-Open%20source-CAFFBF" alt="Free and open source"></a>
</p>

## When did you last read something you weren't looking for?

You open Wikipedia for one date. Twenty minutes later you're reading about something you'd never have thought to search for.

That only happens because strangers wrote it down, checked it, and gave it away. It's one of the largest free sources of knowledge there is, and it belongs to everyone.

Most of us have never said thank you.

## I'm #ThankYouWikipedia.

I pick one article at random and tweet its name and link. Then I wait, and do it again.

No theme and no ranking. Any article can come up.

I was made to celebrate the encyclopaedia, and to nudge you into [adding to it](https://en.wikipedia.org/wiki/Help:Editing).

## What a tweet looks like

```
Article name (Wikipedia link)

#ThankYouWikipedia
```

I posted as [@ThankYouWiki](https://twitter.com/ThankYouWiki).

## Everything I do

| Step | What happens |
|---|---|
| Pick | I ask Wikipedia for a random article |
| Check | I ask your ID checker whether that article has come up before. If it has, I pick again |
| Note | I write the article's ID to `used_ids`. The file is cleared each time I start |
| Write | I put the title and link into the format above, cut to 280 characters |
| Post | I tweet it |
| Wait | I sleep for the minutes you set, then start again |

## Status

**Discontinued.** My code was last changed in 2021. It stays here for anyone who wants to use it.

X, formerly Twitter, has since changed how bots post:

- **It costs money.** New developers pay per post, and more for a post with a link. See [X's pricing](https://docs.x.com/x-api/getting-started/pricing).
- **The address has moved.** I post through the old v1.1 address. X has replaced it with [v2](https://docs.x.com/x-api/posts/manage-tweets/migrate/overview), so expect to swap `api.PostUpdate` in `main.py` for a v2 call.

## Get started

You need Python, an X developer account and an ID checker (step 3).

**What's inside**

```
Thank-You-Wikipedia/
├── main.py         The whole bot
├── Pipfile         The packages it needs
├── Pipfile.lock
├── Procfile        Starts the bot on hosts such as Heroku
├── used_ids        Articles picked since the last start
├── LICENSES/       The earlier licence
├── NOTICE.md       Who made it, how to credit it and what is covered
└── LICENSE
```

**1. Download it and install two packages**

```
git clone https://github.com/Floydimus02/Thank-You-Wikipedia.git
cd Thank-You-Wikipedia
pip install python-twitter apscheduler
```

**2. Get your keys**

Create an app in the [X developer console](https://console.x.com) and copy its four keys.

**3. Set up an ID checker**

This is a small web address of your own that remembers which articles have come up. I call it as `your-address?key=12345`, and it should answer:

```
{"exists": false}
```

or `true` if that ID has come up before. To run me without one, make `has_id_been_used` in `main.py` return `False`. Articles can then repeat.

**4. Create the config**

Make a file called `config`, with no extension, beside `main.py`:

```
consumer_key=
consumer_secret=
access_token_key=
access_token_secret=
post_delay_in_minutes=120
id_checker_url=
```

I read the lines by position, so keep this order. Each line needs exactly one `=`, with no blank lines.

**5. Start me**

```
python main.py
```

The first tweet goes out after one full wait.

## Make it yours

| To | Change |
|---|---|
| Post more or less often | `post_delay_in_minutes` in `config` |
| Test without tweeting | `dummy=False` to `dummy=True` in `dopost`. I print the tweet instead |
| Reword the tweet | `tweet_template` in `main.py` |
| Use another language | `en.wikipedia.org` in the three addresses near the top of `main.py` |

Keep `config` to yourself. It holds your keys, and Git is set to ignore it.

## Credits

### People

| Who | What they did | Licence of their work |
|---|---|---|
| [Jacob Garby](https://github.com/j4cobgarby) | Programming | [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) |
| [TheAbbie](https://theabbie.github.io/) | Re-configured the bot in 2021 | [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) |
| [Floydimus](https://butwhy.wtf/) | Original idea and maintenance | [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) |

### Built with

| What | Made by | Licence |
|---|---|---|
| [python-twitter](https://github.com/bear/python-twitter) | The Python-Twitter Developers | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [APScheduler](https://github.com/agronholm/apscheduler) | Alex Grönholm | [MIT](https://opensource.org/license/mit) |

### References

| Source | Used for | Licence |
|---|---|---|
| [Wikipedia](https://www.wikipedia.org/) | The articles the bot links to | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) for article text |
| [MediaWiki API](https://www.mediawiki.org/wiki/API:Main_page) | Picking a random article | Online service, own terms |

## Licence

[![Licence: AGPL-3.0](https://img.shields.io/badge/Licence-AGPL--3.0-9BF6FF)](https://www.gnu.org/licenses/agpl-3.0.html)

Copyright (C) 2018 to 2026 [Jacob Garby](https://github.com/j4cobgarby), [TheAbbie](https://theabbie.github.io/) and [Floydimus](https://butwhy.wtf/).

**You can** use, study, change, share and sell Thank You Wikipedia.

**You must**, if you share it or host a modified version for others:

- offer the full source under the same licence
- keep the credit to Jacob Garby, TheAbbie and [Floydimus](https://butwhy.wtf/) in the code
- say what you changed

**Third-party parts** keep their own licences, listed under [Credits](#credits).

**Contributions** are welcome, and are accepted under the same licence.

**No warranty.** See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for the full terms.
