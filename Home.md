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

* Download:
  * [[WhatWeb 0.4.9|https://github.com/urbanadventurer/WhatWeb/releases/tag/v0.4.9]] - Stable - 23rd November 2017
  * [[WhatWeb 0.4.7|http://www.morningstarsecurity.com/downloads/whatweb-0.4.7.tar.gz]] - Old - April 5th 2011
* Check out the [[Features|Features]] which have earned WhatWeb community [[recognition|Credits]].
* [[Learn what makes WhatWeb a next generation web scanner|https://github.com/urbanadventurer/WhatWeb/wiki/Related-Projects]].
* Find out how to [[Install WhatWeb|Installation]], see the list of [[Plugins|http://github.com/urbanadventurer/WhatWeb/tree/master/plugins/]] or find out about WhatWeb [[Usage|Usage]] and [[Advanced Usage|Advanced Usage]].
* Learn how you can [[contribute|https://github.com/urbanadventurer/WhatWeb/wiki/Writing-WhatWeb-Plugins]] to make WhatWeb better!


What is WhatWeb?
-----------------------
WhatWeb identifies websites. Its goal is to answer the question, "What is that Website?". WhatWeb recognises web technologies including content management systems (CMS), blogging platforms, statistic/analytics packages, JavaScript libraries, web servers, and embedded devices. WhatWeb has over 1700 plugins, each to recognise something different. WhatWeb also identifies version numbers, email addresses, account IDs, web framework modules, SQL errors, and more.

WhatWeb can be stealthy and fast, or thorough but slow. WhatWeb supports an aggression level to control the trade off between speed and reliability. When you visit a website in your browser, the transaction includes many hints of what web technologies are powering that website. Sometimes a single webpage visit contains enough information to identify a website but when it does not, WhatWeb can interrogate the website further. The default level of aggression, called 'stealthy', is the fastest and requires only one HTTP request of a website. This is suitable for scanning public websites. More aggressive modes were developed for use in penetration tests.

Most WhatWeb plugins are thorough and recognise a range of cues from subtle to obvious. For example, most WordPress websites can be identified by the meta HTML tag, e.g. '<meta name="generator" content="WordPress 2.6.5">', but a minority of WordPress websites remove this identifying tag but this does not thwart WhatWeb. The WordPress WhatWeb plugin has over 15 tests, which include checking the favicon, default installation files, login pages, and checking for "/wp-content/" within relative links.

-----------------------

"Seems like this is an application that needs a permanent place in your tool arsenal." [[PenTestIT.com|http://www.pentestit.com/2010/08/18/update-whatweb-v045/]]

"With stealth-mode turned all the way up to 11 it's less intrusive than the Google crawler and eminently suitable for large scale internet scanning." [[VulnerabilityAssessment.co.uk|http://www.vulnerabilityassessment.co.uk/whatweb.htm]]

"The tool WhatWeb needs to be added to any pen tester’s arsenal."
[[blog.tevora.com|http://blog.tevora.com/info/whatweb-tool-for-pen-testers/]]

"[BlindElephant and WhatWeb] are handy tools for web site owners, penetration testers and vulnerability testing." [[HackerTarget.com|http://hackertarget.com/2010/09/hackertarget-com-online-blindelephant-and-whatweb-scanning/]]


News
-----------------------

**September 2017**

* [[WhatWeb 0.4.9|https://github.com/urbanadventurer/WhatWeb/releases/tag/v0.4.9]] released!

**June 2016**

* Lots has been happening and WhatWeb is still in active development. Check the ChangeLog.

**November 2011**

* `Project milestone : 1,500 plugins!`

**July 2011**

* WhatWeb was declared one of the best applications for web application fingerprinting in the [Web Application finger printing Methods/Techniques and Prevention](http://anantshri.info/articles/web_app_finger_printing.html) paper by [Anant Shrivastava](http://anantshri.info/)

**April 2011**

* `Project milestone : 1,000 plugins!`
* [[WhatWeb 0.4.7 released on April 5th 2011|http://www.morningstarsecurity.com/downloads/whatweb-0.4.7.tar.gz]]
* WhatWeb mentioned in [[BackTrack 4: Assuring Security by Penetration Testing|http://www.amazon.com/BackTrack-Assuring-Security-Penetration-Testing/dp/1849513945]] written by Shakeel Ali and Tedi Heriyanto.

**March 2011**

* [[WhatWeb 0.4.6 released on March 25th 2011|http://www.morningstarsecurity.com/downloads/whatweb-0.4.6.tar.gz]]
* WhatWeb was used in the [[HackerTarget.com|http://hackertarget.com/]] Web Tech Report 2011:
  * [[Part 1|http://hackertarget.com/2011/03/web-tech-2011-report/]]
  * [[Part 2|http://hackertarget.com/2011/04/web-tech-2011-part-2/]]

**February 2011**

* [[WhatWeb has been integrated into VulnIT 3.0|http://www.vulnit.com/en/vulnitWatch.php]]

**December 2010**

* WhatWeb added to [[VulnerabilityAssessment.co.uk|http://www.vulnerabilityassessment.co.uk/whatweb.htm]]

**November 2010**

* WhatWeb's first birthday! One year since WhatWeb 0.3 was released on November 2nd 2009 at Kiwicon III.
* [[WhatWeb has been integrated into BackBox|http://twitter.com/backboxlinux/status/3858305776623616]]
* WhatWeb added to the Rochester Institute of Technology [[SPARSA Wiki|http://sparsa-wiki.rit.edu/index.php/Tactical_Web_Application_Penetration_Testing_Methodology]] (Security Practices and Research Student Association)
* [[WhatWeb|http://www.morningstarsecurity.com/research/whatweb/]] and [[BlindElephant|http://blindelephant.sourceforge.net/]] were featured in the How Does Your Gut Stack Up presentation at [[Kiwicon4|https://kiwicon.org/the-con/talks/]].
  * How Does Your Gut Stack Up - no videos - 6,890 KB
  * How Does Your Gut Stack Up - slides+videos - Low Quality NSV - 14,452 KB
  * How Does Your Gut Stack Up - slides+videos - High Quality AVI - ~115MB

**October 2010**

* `Project milestone : 500 plugins!`
* [[WhatWeb has been integrated into NodeZero|http://netinfinity.org/tools]]
* WhatWeb mentioned in the [[Scanning The Interwebs (Hunting for The Vulnerable Web Application)|http://www.hackerhalted.com/Portals/2/Presentation%20Archives/Scanning%20The%20Interwebs(Hunting%20for%20The%20Vulnerable%20Web%20Application-Sean%20Arries.pdf]] presentation by Sean Arries at Hacker Halted 2010.

**September 2010**

* [[WhatWeb has been integrated into Backtrack|http://www.backtrack-linux.org/forums/tool-requests/2582-whatweb-website-fingerprinting.html]]
* WhatWeb has been included on the DVD supplement to the Russian hacking magazine [[Хакер volume 140|http://www.xakep.ru/magazine/xa/140/default.asp]]

**August 2010**

* [[WhatWeb has been integrated into Pentoo|https://www.pentoo.ch/pentoo/browser/portage/trunk/net-analyzer/whatweb?rev=1701]]
* WhatWeb 0.4.5 was featured on [[Packetstorm Security|http://packetstormsecurity.org/]] during August 2010.
* [[WhatWeb 0.4.5 released on August 17th 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.5.tar.gz]]
* A [[modsecurity rule for WhatWeb|http://updates.atomicorp.com/channels/rules/delayed/modsec/20_asl_useragents.conf]] has been added to AtomiCorp's rule set.
  * Avoiding the rule is as easy as using the `-U` or `--user-agent` command line option.

**July 2010**

* WhatWeb 0.4.4 was featured on [[Packetstorm Security|http://packetstormsecurity.org/]] during July 2010
* [[WhatWeb has been integrated into BlackArch|https://blackarch.org/recon.html]]

**June 2010**

* `Project milestone : 100 plugins!`
* [[WhatWeb 0.4.4 released on 29th June 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.4.tar.gz]]

**May 2010**

* [[WhatWeb 0.4.3 released on 24th May 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.3.tar.gz]]

**April 2010**

* [[WhatWeb 0.4.2 released on 30th April 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.2.tar.gz]]

**March 2010**

* [[WhatWeb 0.4.1 released on 28th March 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.1.tar.gz]]
* [[WhatWeb 0.4 released on 14th March 2010|http://www.morningstarsecurity.com/downloads/whatweb-0.4.tar.gz]]
* A [[Snort IDS rule for WhatWeb|http://article.gmane.org/gmane.comp.security.ids.snort.emerging-sigs/4262/match=whatweb]] has been created.
  * Avoiding the rule is as easy as using the `-U` or `--user-agent` command line option.

**November 2009**

* [[WhatWeb 0.3 released on 2nd November 2009|http://www.morningstarsecurity.com/downloads/whatweb-0.3.tar.gz]]


Development
-----------------------

* [[Open Issues|https://github.com/urbanadventurer/WhatWeb/issues]]
* [[Known Issues|Known Issues]]
* [[Discussion|Discussion]]
* [[To Do|To-Do]]
* [[Resources for writing plugins|Sources-for-Plugin-Writing]]
* [[How to develop WhatWeb plugins|How to develop WhatWeb plugins]]
* [[Plugin Development Tools|https://github.com/urbanadventurer/WhatWeb/tree/master/plugin-development/]]
