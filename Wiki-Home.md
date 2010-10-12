Wiki Home
===================================

Welcome to the WhatWeb wiki homepage!


About WhatWeb
-----------------------

[[README|http://github.com/urbanadventurer/WhatWeb/blob/master/README]]

[[Features|Features]]

[[Usage|Usage]]

[[Installation|http://github.com/urbanadventurer/WhatWeb/blob/master/INSTALL]]

Development
-----------------------

[[Discussion|Discussion]]

[[Known Issues|Known Issues]]

**Plugins**

[[How to develop WhatWeb plugins|How to develop WhatWeb plugins]]

[[Plugins|http://github.com/urbanadventurer/WhatWeb/tree/master/plugins/]]

[[Plugins [TO DO]|http://github.com/urbanadventurer/WhatWeb/wiki/Plugins-%5BTO-DO%5D]]

[[Plugin Development Tools|http://github.com/urbanadventurer/WhatWeb/tree/master/plugin-development/]]

Related Projects
-----------------------

WhatWeb is unique however there are some web projects with the same goal of identifying a website.

[[WhatWeb.net|http://www.whatweb.net/]]

Brendan Coles has set up a web frontend to WhatWeb.


[[Blind Elephant|http://blindelephant.sourceforge.net/]]

The BlindElephant Web Application Fingerprinter attempts to discover the version of a (known) web application by comparing static files at known locations against precomputed hashes for versions of those files in all all available releases. The technique is fast, low-bandwidth, non-invasive, generic, and highly automatable.


[[WAFP - Web Application Finger Printing|http://www.mytty.org/wafp]]

WAFP identifies systems by requesting a large quantity of URLs and comparing md5 sums of the results against a database. This method is reliable for known systems in the database and it is simple to add new ones. Unlike whatweb, this method is intrusive and will create a lot of webserver log entries.


[[Wappalyzer|https://addons.mozilla.org/en-US/firefox/addon/10229]]

This is the most similar project to WhatWeb.
Firefox plugin identifies sites using 1 regexp each. Only looks for obvious identifiers like meta generator tags. Sends all recognized URLs to a DB. Has nice icons


[[w3af|http://w3af.sourceforge.net]]

Very slight overlap of features in the grep and discovery scripts section.


[[HTTPRecon|http://w3dt.net/tools/httprecon/]]

No feature overlap, fingerprints the HTTP Server.

[[http://www.net-square.com/httprint/httprint_paper.html]]

[[http://www.darknet.org.uk/2007/09/httprint-v301-web-server-fingerprinting-tool-download/]]


[[Nmap version scan|http://nmap.org/]]

Nmap shows some info about HTTP servers when using version scan, eg. nmap -sV -p80 treshna.com


[[THC's Amap|http://thc.org/thc-amap/]]

This tool is an application fingerprint scanner which can identify an HTTP protocol server. It doesn't identify types of HTTP servers.


[[What's that web server running 1.0 (whatweb.exe)|http://www.spambutcher.com/whatweb.html]]

This shares the same name and goal but is shit. It ONLY uses the HTTP Server string. For example 'Apache/2.0.55 (Ubuntu) PHP/5.1.2'


[[http-stats.com|http://www.http-stats.com/]]

Lots of info about HTTP server names


[[BuiltWith.com|http://www.BuiltWith.com/]]

Stats of popularity of web stuff.

