The next release of WhatWeb will be version 0.4.8.

Note: The roadmap itself is brand new and still under development.

**Fix Issues**

Resolve these issues:

* [[Issue 39|https://github.com/urbanadventurer/WhatWeb/issues/issue/39]] - Both XML and MagicTree XML output are malformed when appended to an existing log file.
* [[Issue 42|https://github.com/urbanadventurer/WhatWeb/issues#issue/42]] - `-p` argument fails for plugin names when both names and paths are provided
* [[Issue 43|https://github.com/urbanadventurer/WhatWeb/issues#issue/43]] - non-English ASCII characters cause a partial overwrite of some ouput data

**MD5 Matches**

More plugin md5 matches for static files. WAFP and BlindElephant style.

**Logging**

WhatWeb features Mongo database support however sqlite is much easier to set up.

Does anyone want support for logging to sqlite3 databases? Please let us know your thoughts on how the data should be organized, such as table names, column names, etc.


**Aggression Level Five**

Aggression level 5 will be used for requests which are directly related to compromising the security of a device or service without exploitation.

This includes requests designed to discover weak access controls caused by misconfiguration and requests designed to retrieve information from known information disclosure issues.

* Update Cisco-IOS plugin to determine if the device requires authorization using `/level/[INTEGER]/exec/-` requests
* Attempt login with default www-authorization credentials `basic|digest base64(user:pass)`
* Allow plugins to set custom headers, such as `www-authenticate` and `cookies`

**Categorization**

bcoles: I've trialled categorizing the plugins to determine the easiest way to implement directory based categorization. I know I've dropped a few plugins in the wrong directories. If you want to meticulously re-categorize 500+ plugins then be my guest. Here's what I came up with : [[http://whatweb.net/plugins-categorized.zip]]

Categories:

* client-side
* framework
* hardware
* host
* language
* misc
* server
* vendor
* web-app

Issues I faced while categorizing :

    * About 50 plugins (~10%) are in ./plugins/misc category
    * Should proxy servers go under ./plugins/misc or ./plugins/server? Should HTTP and Proxy servers be in separate directories?
    * ./plugins/vendor could perhaps be split into ./plugins/hosting and ./plugins/third-party, however ./plugins/client-side libraries are often third-party resources as well.
    * ./plugins/web-app is rather vague as a category. About 400 (~60%) plugins are in this category. Splitting this category results in duplication of content which is probably best solved with symlinks?
    * Do we need sub categories? Do we need more categories? Is that over specializing? I think it would be
    * Indecision - For example, where does WebDAV belong?

Goals of categorisation:

* Run all plugins for a certain category:

`./whatweb -c SCADA`


* Display and group by categories in logging/output:

```
http://example.com [200]
HTML-Elements: Title, Meta-Generator, Script, Frame
Server: Apache
Web-App: Wordpress
```

* Multiple categories for plugins:

  * ordered by priority, ie, where conflicts exist in grouping, go with the first option.

```
category ["SCADA", "Device"]
```
