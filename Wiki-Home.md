Wiki Home
===================================

Welcome to the WhatWeb wiki homepage!


Development
-----------------------

**How to develop WhatWeb plugins**

[[http://github.com/urbanadventurer/WhatWeb/wiki/How-to-develop-WhatWeb-plugins]]


Related Projects
-----------------------
WhatWeb is unique however there are some web projects with the same goal of identifying a website.

**WhatWeb.net**

Brendan Coles has set up a web frontend to WhatWeb.
[[http://www.whatweb.net/]]

**Blind Elephant**

The BlindElephant Web Application Fingerprinter attempts to discover the version of a (known) web application by comparing static files at known locations against precomputed hashes for versions of those files in all all available releases. The technique is fast, low-bandwidth, non-invasive, generic, and highly automatable.
[[http://blindelephant.sourceforge.net/]]

**WAFP - Web Application Finger Printing**

WAFP identifies systems by requesting a large quantity of URLs and comparing md5 sums of the results against a database. This method is reliable for known systems in the database and it is simple to add new ones. Unlike whatweb, this method is intrusive and will create a lot of webserver log entries.
[[http://www.mytty.org/wafp]]

**Wappalyzer**

This is the most similar project to WhatWeb.
Firefox plugin identifies sites using 1 regexp each. Only looks for obvious identifiers like meta generator tags. Sends all recognized urls to a DB. Has nice icons
[[https://addons.mozilla.org/en-US/firefox/addon/10229]]

**w3af**

Very slight overlap of features in the grep and discovery scripts section.
[[http://w3af.sourceforge.net]]

**HTTPRecon**

No feature overlap, fingerprints the HTTP Server
[[http://w3dt.net/tools/httprecon/]]
[[http://www.net-square.com/httprint/httprint_paper.html]]
[[http://www.darknet.org.uk/2007/09/httprint-v301-web-server-fingerprinting-tool-download/]]

**Nmap version scan**

Nmap shows some info about HTTP servers when using version scan, eg. nmap -sV -p80 treshna.com

**THC's Amap**

This tool is an application fingerprint scanner which can identify an HTTP protocol server. It doesn't identify types of HTTP servers.

**What's that web server running 1.0 (whatweb.exe)**

This shares the same name and goal but is shit. It ONLY uses the HTTP Server string. For example 'Apache/2.0.55 (Ubuntu) PHP/5.1.2'
[[http://www.spambutcher.com/whatweb.html]]

**http-stats.com**

Lots of info about HTTP server names
[[http://www.http-stats.com/]]

**BuiltWith.com**

Stats of popularity of web stuff.
[[http://www.BuiltWith.com/]]
