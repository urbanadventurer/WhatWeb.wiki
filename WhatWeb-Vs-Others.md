The following is a non-biased comparison about WhatWeb vs other tools concerning with similar functionality. 

* [[fingerprint-http-cpanel|http://itsecuritysolutions.org/2010-02-06_fingerprint-http-cpanel/]]  [WhatWeb Coverage: 100%]

* [[What's that web server running 1.0 (whatweb.exe)|http://www.spambutcher.com/whatweb.html]]   [WhatWeb Coverage: 100%]

* [[HTTP Server Type|http://sourceforge.net/projects/httptype/]]    [WhatWeb Coverage: 100%]

* [[Simple HTTP Scanner|http://sourceforge.net/projects/shttpscanner/]]    [WhatWeb Coverage: 100%]

* [[1st SEO Meta Extractor|http://www.brothersoft.com/1st-seo-meta-extractor-41192.html]]   [WhatWeb Coverage: 100%]

* [[multi-threaded scanner for webdav-enabled servers|http://www.pentestit.com/2009/05/20/source-code-perl-multithreaded-scanner-webdavenabled-servers/]]    [WhatWeb Coverage: 100%]

* [[Metoscan|http://www.securiteam.com/tools/5CP0O20IAK.html]]

   WhatWeb enumerates the allowed HTTP methods by passively checking for the `Allow:` HTTP header, where as [[Metoscan|http://www.securiteam.com/tools/5CP0O20IAK.html]] works by testing a URL and checking the responses for the different probes.

* [[inspathx|http://code.google.com/p/inspathx/]]   
   WhatWeb searches for error patterns in a page or pages (in recursive mode) that link from the target url whereby inpathx uses the knowledge of particular web application to look for error patterns in every of its source pages - [[http://inspathx.googlecode.com/svn/trunk/sample_logs/localhost_wp_.log]] .  You can fill this gap by writing bash script that reads each file name from source directories, converts it to URL, feeds each URL to WhatWeb and asks it to search for possible error flaws.

* [[Blind Elephant|http://blindelephant.sourceforge.net/]]

  The BlindElephant Web Application Fingerprinter attempts to discover the version of a (known) web application by comparing static files at known  locations against precomputed hashes for versions of those files in all all available releases. The technique is fast, low-bandwidth, non-invasive, generic,  and highly automatable. WhatWeb doesn't currently possess much of known application version fingerprints. Although Blind Elephant is similar to WhatWeb's aggressive mode, the main purpose of WhatWeb is to identify as many as applications as possible regardless of versioning information.


* [[WAFP - Web Application Finger Printing|http://www.mytty.org/wafp]]

  WAFP identifies systems by requesting a large quantity of URLs and comparing md5 sums of the results against a database. This method is reliable for known systems in the database and it is simple to add new ones.  WhatWeb doesn't currently possess much of known application version fingerprints. Although WAFP is similar to WhatWeb's aggressive mode, the main purpose of WhatWeb is to identify as many as applications as possible regardless of versioning information.


* [[Wappalyzer|https://addons.mozilla.org/en-US/firefox/addon/10229]]

  Wappalyzer, a firefox plugin, identifies sites using 1 regexp each. Only looks for obvious identifiers like meta generator tags. Sends all recognized URLs to a DB. Has nice icons. Although WhatWeb covers more depth of checks than Wappalyzer's database, Wappalyzer has some client side checks that WhatWeb is planned to cover in the future. 


* [[w3af|http://w3af.sourceforge.net]]

  The purpose of WhatWeb is the same as that of  grep and discovery scripts section of w3af. However, w3af focuses more on application auditing. Currently, there are a few overlapping features such as errorPages, error500, metaTags, favicon_identification, serverHeader, serverStatus...etc.

* NMap NSE Plugins

  NMap plugin developers have also been trying for full-fledged web app fingerprinters  -   [[http://pastebin.com/jBrMGa7A]]
  Currently these plugins are in development state.


