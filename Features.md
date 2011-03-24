Identify content management systems (CMS), blogging platforms, stats/analytics packages, javascript libraries, servers, embedded devices and more. When you visit a website in your browser the transaction includes many unseen hints about how the webserver is set up and what software is delivering the webpage. Some of these hints are obvious, eg. "Powered by XYZ" and others are more subtle. WhatWeb recognises these cues and reports what it finds.

WhatWeb has over 900 plugins and needs community support to develop more. Plugins can identify systems with obvious identifying hints removed by also looking for subtle clues. For example, a WordPress site might remove the tag `<meta name="generator" content="WordPress 2.6.5">` but the WordPress plugin also looks for "wp-content" which is less easy to disguise. Plugins are flexible and can return any datatype, for example plugins can return version numbers, email addresses, account ID's and more.

There are both passive and aggressive plugins. Passive plugins use information on the page, in cookies and in the URL to identify the system. A passive request is as light weight as a simple `GET / HTTP/1.1` request. Aggressive plugins guess URLs and request more files. Plugins are easy to write, you don't need to know ruby to make them.

Matches
---------------

Matches are made with:

* Text strings (case sensitive)
* Regular expressions
* Google Hack Database queries (limited set of keywords)
* MD5 hashes
* URL recognition
* HTML tag patterns
* Custom ruby code for passive and aggressive operations
* and more... 

Aggressive Plugins
---------------
There are currently more than 50 aggressive plugins for WhatWeb, including Joomla, phpBB, FluxBB, OSCommerce, Tomcat and more.

With the `passive` plugin we know that `ardentcreative.co.nz` is running `Joomla version 1.5`

```bash
$ ./whatweb ardentcreative.co.nz

http://ardentcreative.co.nz [301] HTTPServer[Apache], RedirectLocation[http://www.ardentcreative.co.nz/], Title[301 Moved Permanently], Header-Hash[0670664f07b972398a96c6a58e812c2d], MD5[0670664f07b972398a96c6a58e812c2d]

http://www.ardentcreative.co.nz/ [200] Cookies[e964b8ff6be2b1058b145da14a39e90d], MetaGenerator[Joomla! 1.5 - Open Source Content Management], Joomla[1.5], Google-Analytics[GA][791888], HTTPServer[Apache], Title[Ardent Creative, Christchurch Web Design], Footer-Hash[a19d726fa577100ccaec0c61b1bf8ea7], MD5[fcb3ec0dfafae53dfdef2e991a24f1c1], Div-Span-Structure[e56dd07d6f482ee11873e4ea99a9e6a8], Header-Hash[4379923363b07114470ba24584214e3f]
```

With the `aggressive` plugin we know that `ardentcreative.co.nz` is running `Joomla version 1.5.13 - 1.5.14`

```bash
$ ./whatweb -a 3 ardentcreative.co.nz

http://ardentcreative.co.nz [301] HTTPServer[Apache], RedirectLocation[http://www.ardentcreative.co.nz/], Title[301 Moved Permanently], Header-Hash[0670664f07b972398a96c6a58e812c2d], MD5[0670664f07b972398a96c6a58e812c2d]

http://www.ardentcreative.co.nz/ [200] Cookies[e964b8ff6be2b1058b145da14a39e90d], MetaGenerator[Joomla! 1.5 - Open Source Content Management], Joomla[1.5,1.5.15], Google-Analytics[GA][791888], HTTPServer[Apache], Title[Ardent Creative, Christchurch Web Design], Footer-Hash[a19d726fa577100ccaec0c61b1bf8ea7], MD5[fcb3ec0dfafae53dfdef2e991a24f1c1], Div-Span-Structure[e56dd07d6f482ee11873e4ea99a9e6a8], Header-Hash[4379923363b07114470ba24584214e3f]
```

Do not use aggressive plugins with recursive site crawling. WhatWeb has no understanding of a website, instead it currently treats each URL separately.

It also has no caching so if you use aggressive plugins with recursion you will fetch the same files multiple times. The same is true for aggressive modes on redirecting URLs.



Recursive Spider
---------------
The recursion option is used to scan some or all of a website with WhatWeb. Recursive spidering will follow each link on a webpage if it is within the same website, then repeat the process on the followed pages.

The configurable settings for recursive spidering are:

--recursion, -r Follow links recursively. Only follows links under the path (default: off)

--depth, -d Maximum recursion depth (default: 3)

--max-links, -m Maximum number of links to follow on one page (default: 25)

The spider skips this hard-coded list of file extensions, however you can change these extensions with the `--spider-skip-extensions` command line option:
`.zip, .gz, .tar, .jpg, .exe, .png, .pdf`

Limitations of the spidering. This follows links in `a` tags, these are the HTML tags designed specifically for links. The spider does not obtain urls from other sources. Some good choices for future improvement are image tags, eg. `img src="/images/boats.jpg"`, form tags, eg. `form action="/vote.php"`, url paths in CSS files, etc.

The spider is provided by Anemone, a third party ruby gem. It doesn't follow redirects. For example the URL `treshna.com` will fail and `www.treshna.com` will produce results.
