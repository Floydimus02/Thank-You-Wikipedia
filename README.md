# Table of contents:
- [Wikipedia bot](#wikipedia-bot)  
- [Current features](#current-features)  
- [Tweet format](#tweet-format)
- [How to use](#how-to-use)  
- [Credits](#credits)  
<a name="headers"/>

## Wikipedia bot:
One of the largest free information sourcing media for decades, Wikipedia has been a liberal space that is firmly rooted in knowledge for all. Here's a space to celebrate the largest, most accessible encyclopaedia and more importantly, the spirit of spreading and ideas. Follow our Twitter to be updated with interesting Wiki articles as we encourage you to contribute quality content to this free knowledge base.

This Twitter bot created as a tribute to, once configured, periodically tweets the link to -- and a summary of -- random articles from wikipedia.


## Current features:
 - Does as the description says
 - Customisable delay between sending
 - A config file to do so!


## Tweet format:
We follow the below format:

```
Contribute to the free encyclopedia!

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


## Credits:
- Programmed by [j4cobgarby](https://github.com/j4cobgarby)
- Original idea by and maintainer of this repository [_Floydian](http://www.prismo.net/about)
- Project created under the banner of [Prismo laboratory](http://www.prismo.net)