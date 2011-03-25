```
                  .$$$     $.                                   .$$$     $.                  
                  $$$$     $$. .$$$  $$$ .$$$$$$.  .$$$$$$$$$$. $$$$     $$. .$$$$$$$. .$$$$$$.                  
                  $ $$     $$$ $ $$  $$$ $ $$$$$$. $$$$$ $$$$$$ $ $$     $$$ $ $$   $$ $ $$$$$$.                  
                  $ `$     $$$ $ `$  $$$ $ `$  $$$ $$' $ `$ `$$ $ `$     $$$ $ `$      $ `$  $$$'                  
                  $. $     $$$ $. $$$$$$ $. $$$$$$ `$  $. $  :' $. $     $$$ $. $$$$   $. $$$$$.                  
                  $::$  .  $$$ $::$  $$$ $::$  $$$     $::$     $::$  .  $$$ $::$      $::$  $$$$                  
                  $;;$ $$$ $$$ $;;$  $$$ $;;$  $$$     $;;$     $;;$ $$$ $$$ $;;$      $;;$  $$$$                  
                  $$$$$$ $$$$$ $$$$  $$$ $$$$  $$$     $$$$     $$$$$$ $$$$$ $$$$$$$$$ $$$$$$$$$'                  
```

WhatWeb identifies content management systems (CMS), blogging platforms, stats/analytics packages, javascript libraries, servers, embedded devices and more. When you visit a website in your browser the transaction includes many unseen hints about how the webserver is set up and what software is delivering the webpage. Some of these hints are obvious, eg. "Powered by XYZ" and others are more subtle. WhatWeb recognises these cues and reports what it finds.

WhatWeb has over 900 plugins and needs community support to develop more. Plugins can identify systems with obvious identifying hints removed by also looking for subtle clues. For example, a WordPress site might remove the tag `<meta name="generator" content="WordPress 2.6.5">` but the WordPress plugin also looks for "wp-content" which is less easy to disguise. Plugins are flexible and can return any datatype, for example plugins can return version numbers, email addresses, account ID's and more.

There are both passive and aggressive plugins. Passive plugins use information on the page, in cookies and in the URL to identify the system. A passive request is as light weight as a simple `GET / HTTP/1.1` request. Aggressive plugins guess URLs and request more files. Plugins are easy to write, you don't need to know ruby to make them.

New to WhatWeb?
----------------------

* **Download**
  * [[WhatWeb 0.4.6|http://www.morningstarsecurity.com/downloads/whatweb-0.4.6.tar.gz]] - Stable - March 25th 2011
  * [[WhatWeb 0.4.7-dev|http://github.com/urbanadventurer/WhatWeb/archives/master]] - Development Build
  * [[WhatWeb 0.4.7-dev-unstable|http://github.com/bcoles/WhatWeb/archives/master]] - Unstable Development Build
* Check out the [[Features|Features]] which have earned WhatWeb community [[recognition|Credits]].
* [[Learn what makes WhatWeb a next generation web scanner|https://github.com/urbanadventurer/WhatWeb/wiki/Related-Projects]].
* Find out how to [[Install WhatWeb|Installation]], see the list of [[Plugins|http://github.com/urbanadventurer/WhatWeb/tree/master/plugins/]] or find out about WhatWeb [[Usage|Usage]] and [[Advanced Usage|Advanced Usage]].
* Learn how you can [[contribute|https://github.com/urbanadventurer/WhatWeb/wiki/Writing-WhatWeb-Plugins]] to make WhatWeb better!


News
-----------------------

**March 2011**

* [[WhatWeb 0.4.6 released on March 25th 2011|http://www.morningstarsecurity.com/downloads/whatweb-0.4.6.tar.gz]].

**February 2011**

* [[WhatWeb has been integrated into VulnIT 3.0|http://www.vulnit.com/en/vulnitWatch.php]]

**December 2010**

* WhatWeb added to [[VulnerabilityAssessment.co.uk|http://www.vulnerabilityassessment.co.uk/whatweb.htm]]

**November 2010**

* WhatWeb's first birthday! One year since WhatWeb 0.3 was released on November 2nd 2009 at Kiwicon III.
* [[WhatWeb has been integrated into BackBox|http://twitter.com/backboxlinux/status/3858305776623616]].
* WhatWeb added to the Rochester Institute of Technology [[SPARSA Wiki|http://sparsa-wiki.rit.edu/index.php/Tactical_Web_Application_Penetration_Testing_Methodology]] (Security Practices and Research Student Association)
* [[WhatWeb|http://www.morningstarsecurity.com/research/whatweb/]] and [[BlindElephant|http://blindelephant.sourceforge.net/]] were featured in the How Does Your Gut Stack Up presentation at [[Kiwicon4|https://kiwicon.org/the-con/talks/]].
  * How Does Your Gut Stack Up - no videos - 6,890 KB
  * How Does Your Gut Stack Up - slides+videos - Low Quality NSV - 14,452 KB
  * How Does Your Gut Stack Up - slides+videos - High Quality AVI - ~115MB

**October 2010**

* `Project milestone : 500 plugins!`

**September 2010**

* [[WhatWeb has been integrated into Backtrack|http://www.backtrack-linux.org/forums/tool-requests/2582-whatweb-website-fingerprinting.html]].
* WhatWeb has been included on the DVD supplement to the Russian hacking magazine [[Хакер volume 140|http://www.xakep.ru/magazine/xa/140/default.asp]].

**August 2010**

* [[WhatWeb has been integrated into Pentoo|https://www.pentoo.ch/pentoo/browser/portage/trunk/net-analyzer/whatweb?rev=1701]].
* WhatWeb 0.4.5 was featured on [[Packetstorm Security|http://packetstormsecurity.org/]] during August 2010.
* [[WhatWeb 0.4.5 released on August 17th 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.5.tar.gz]].
* A [[modsecurity rule for WhatWeb|http://updates.atomicorp.com/channels/rules/delayed/modsec/20_asl_useragents.conf]] has been added to AtomiCorp's rule set.
  * Avoiding the rule is as easy as using the -U or --user-agent command line option.

**July 2010**

* WhatWeb 0.4.4 was featured on [[Packetstorm Security|http://packetstormsecurity.org/]] during July 2010.

**June 2010**

* `Project milestone : 100 plugins!`
* [[WhatWeb 0.4.4 released on 29th June 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.4.tar.gz]].

**May 2010**

* [[WhatWeb 0.4.3 released on 24th May 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.3.tar.gz]]. 

**April 2010**

* [[WhatWeb 0.4.2 released on 30th April 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.2.tar.gz]]. 

**March 2010**

* [[WhatWeb 0.4.1 released on 28th March 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.1.tar.gz]].
* [[WhatWeb 0.4 released on 14th March 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.tar.gz]].
* A [[Snort IDS rule for WhatWeb|http://article.gmane.org/gmane.comp.security.ids.snort.emerging-sigs/4262/match=whatweb]] has been created.
  * Avoiding the rule is as easy as using the -U or --user-agent command line option.

**November 2009**

* [[WhatWeb 0.3 released on 2nd November 2009|http://www.morningstarsecurity.com/downloads/whatweb-0.3.tar.gz]].


Development
-----------------------

Read the [[RoadMap|Roadmap]] and developer [[Discussion|Discussion]] regarding the future of WhatWeb.

**Core**

* [[Open Issues|http://github.com/urbanadventurer/WhatWeb/issues]]
* [[Known Issues|Known Issues]]


**Plugins**

* [[Latest Plugins|http://github.com/urbanadventurer/WhatWeb/tree/master/plugins/]]
  * All plugins in the latest development build.
* [[Plugins [Pending]|http://github.com/urbanadventurer/WhatWeb/wiki/Plugins-%5BPending%5D]]
  * Plugins pending peer-review and testing.
* [[Plugins [To Update]|https://github.com/urbanadventurer/WhatWeb/wiki/Plugins-%5BTo-Update%5D]]
  * Plugins which could be improved or contain bugs.
* [[Plugins [To Do]|http://github.com/urbanadventurer/WhatWeb/wiki/Plugins-%5BTO-DO%5D]]
  * Plugins allocated for development.
* [[Resources for writing plugins|Sources-for-Plugin-Writing]]
  * A list of applications not yet allocated for development and how to find live samples.
* [[How to develop WhatWeb plugins|How to develop WhatWeb plugins]]
  * An in depth guide to plugin development with examples and example code.
* [[Plugin Development Tools|http://github.com/urbanadventurer/WhatWeb/tree/master/plugin-development/]]
  * What they do and how to use them.
