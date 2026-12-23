# Table of contents:
- [#ThankYouWikipedia](#thankyouwikipedia)  
- [Tweet format](#tweet-format)
- [How to use](#how-to-use)  
- [Credits](#credits)
- [Licence](#licence)

**This project is discontinued.** The code stays here for anyone who wants to use it.

<a name="headers"/>

## #ThankYouWikipedia:
One of the largest free information sourcing media for decades, Wikipedia has been a liberal space that is firmly rooted in knowledge for all.

Here's a space to celebrate the largest, most accessible encyclopaedia and more importantly, the spirit of spreading and ideas.

Follow our Twitter to be updated with interesting Wiki articles as we encourage you to contribute quality content to this free knowledge base.

This Twitter bot created as a tribute to, once configured, periodically tweets the link to random articles from wikipedia.

To explore and support, follow us at [@ThankYouWiki](https://twitter.com/ThankYouWiki)



## Tweet format:
We follow the below format:

```
Article name (Wikipedia link)

#ThankYouWikipedia
```


## How to use:
You'll need to install two python packages from pip:

```
pip install python-twitter apscheduler
```

Now you satisfy the requirements, you need to set up the API keys, and the time delay. Generate the API keys
from twitter and put them in their corresponding places in the config. Also, choose a time delay.

## Credits

### People

| Who | What they did | Licence of their work |
|---|---|---|
| [Jacob Garby](https://github.com/j4cobgarby) | Programming | [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) |
| [TheAbbie](https://theabbie.github.io/) | Re-configured the bot in 2021 | [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) |
| [Floydimus](https://www.prismo.net/) | Original idea and maintenance | [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) |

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

Copyright (C) 2018 to 2026 [Jacob Garby](https://github.com/j4cobgarby), [TheAbbie](https://theabbie.github.io/) and [Floydimus](https://www.prismo.net/).

**You can** use, study, change, share and sell Thank You Wikipedia.

**You must**, if you share it or host a modified version for others:

- offer the full source under the same licence
- keep the credit to Jacob Garby, TheAbbie and Floydimus in the code
- say what you changed

**Third-party parts** keep their own licences, listed under [Credits](#credits).

**Contributions** are welcome, and are accepted under the same licence.

**No warranty.** See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for the full terms.
