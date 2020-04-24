## Why

Due to Weibo API restrictions ([statuses/user_timeline](https://open.weibo.com/wiki/2/statuses/user_timeline) for other users is restricted and requires approval — well at least back when I wrote the tool), we have to rely on HTML scraping (for weibo.com, which is server rendered) or a private API (m.weibo.cn for mobile site, or api.weibo.cn for mobile apps) to get user timelines. Among these three channels, both weibo.com and api.weibo.cn require authentication, and apparently session cookies for the former is way easier to obtain and does not require using a debugging proxy or writing special application code to obtain. (CAPTCHA for weibo.com logins are also tamer.) m.weibo.cn does not require authentication but time granularity is at most 1 minute, and it suffers heavily from anti-scraping/rate-limiting measures under sustained pull (which also applies to api.weibo.cn). With the above considerations, weibo.com is the most convenient scraping channel, despite having to do crazy regex-based parsing.

The scraper source code is in https://github.com/fanaticscripter/weibo-sofa/blob/master/ws/scraper.py.

## How

As we have established, login session cookies are necessary for scraping, so the practical question is how. Here's a brief tutorial:

- Go to https://weibo.com and log in.

- Now, go to any page, say the default view [https://weibo.com/u/<your_uid>/home](https://weibo.com/).

- Open your browser's developer tools, locate the relevant request (should be the first non-3xx request), copy the value of the `Cookie` header in request headers. Typically (i.e. in every browser I've used) you need to refresh the page after opening developer tools to see the details of the request, unless you opened devtools before navigation.

  If you're not familiar with devtools, here are some resources:
  - Chrome (Network Inspector): https://developers.google.com/web/tools/chrome-devtools/network
  - Firefox (Network Monitor): https://developer.mozilla.org/en-US/docs/Tools/Network_Monitor
  - Couldn't find docs for Safari network inspector; it's rather crappy anyway.

  ![Chrome Network Inspector screenshot](https://user-images.githubusercontent.com/25069575/80248212-0ed6bf00-86a2-11ea-8e34-c8a8189fb17d.png)

- Enter the value (which may look like `login_sid_t=xxxxxxxxxxxxxxxxxxxxxxxx; cross_origin_proto=SSL; _s_tentry=-; ...`) in `conf.ini`, after `cookies = `. In general escaping isn't necessary, with the exception of `%` which needs to be escaped as `%%`. Check https://docs.python.org/3/library/configparser.html for .ini parsing rules.