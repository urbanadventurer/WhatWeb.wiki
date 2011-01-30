**Note to New Contributors**

This page has been created in an attempt to prevent duplicate plugins from being developed. Please read this **before** writing a plugin.

1. Check for your desired plugin(s) in [[./plugins/|http://github.com/urbanadventurer/WhatWeb/tree/master/plugins/]]
2. Check for them on this page and [[Plugins [Pending]|http://github.com/urbanadventurer/WhatWeb/wiki/Plugins-[Pending]/]] page.
3. If you don't find them, add them to this page so that others can see what you'll be doing.
4. Start writing new plugins. Check out [[Writing WhatWeb Plugins|https://github.com/urbanadventurer/WhatWeb/wiki/Writing-WhatWeb-Plugins]] for some tips.
5. Test your plugins well against a wide range of targets - as many different versions as possible.
6. Add your plugin to the [[Plugins [Pending]|https://github.com/urbanadventurer/WhatWeb/wiki/Plugins-%5BPending%5D]] page.
7. Submit your new plugins via [[email| horton.nz[at]gmail.com]] or [[forking|http://help.github.com/forking]] the project or via the [[Issues|http://github.com/urbanadventurer/WhatWeb/issues]] page.


____________________________________________________________________________

### Allocated

These applications are currently allocated for fingerprinting and plugin development.

** yehgdotnet **

* [[Swiftlet|http://swiftlet.org/]]
* [[Helma|http://helma.org/]] (eg, www.pcapr.com)
* [[Obcommerce|http://www.obcommerce.org/]]
* [[vTigerCRM|http://www.vtigercrm.com/]]
* Microsoft Outlook Web Access
* LASAWEB
* [[evercookie|http://samy.pl/evercookie/]]
* cloudflare [by cookie] - http://www.shodanhq.com/?q=__cfduid
* scanner_traces ( find 32 characters in /scan.txt, /zerodayscan.txt  to see if web site webmaster has used online web scanners)
* Juniper Networks Application Acceleration Platform  via (rl-sticky-key and Via header)
* Hacker Safe Scans
  * Identify and differentiate 3rd party hacker safe scan traces and logos
  * 6 Google results for "this website is hacker safe"
    * Beyond Security
    * IIScan
    * Mcfee
    * WebSafe Shield
    * TRUSTe
    * TRUST Guard     
    * SafeTested

```ruby
# Hacker Safe  [[Example URL|http://www.nonijuice.us/cart/tahitian-noni-original.htm]]
  { :url=>"/images/hackersafe.gif", :md5=>"e9bb07c576dc473f2f120d600b410562" },
  { :url=>"/hackersafe.gif", :md5=>"e9bb07c576dc473f2f120d600b410562" },
  { :url=>"/images/hacker_safe.gif", :md5=>"ac092240ec08923021b21189991e3741" },
  { :url=>"/hacker_safe.gif", :md5=>"ac092240ec08923021b21189991e3741" },

# Comodo  [[Example URL|http://www.nonijuice.us/cart/tahitian-noni-original.htm]]
  { :url=>"/images/secure_site.gif", :md5=>"ca98e22a0d22e7ee4bd0263db703cd38" },
  { :url=>"/secure_site.gif", :md5=>"ca98e22a0d22e7ee4bd0263db703cd38" },
```


** bcoles **

* Apache-SSL / Ben-SSL
* Allomani - E-Store
* AlstraSoft E-Friends
* ACC IMoveis `inurl:imoveis.php?id=`
* [[CGI IRC|http://cgiirc.org]]
* [[Kandidat CMS|http://www.kan-studio.ru/]]
* [[MemHT Portal|http://www.memht.com/]]
* [[phpMySport|phpmysport.sourceforge.net]]
* [[Pulse CMS|http://pulsecms.com/demo/]]
* [[Pub-Me CMS|http://www.pub-me.com/]]
* [[Ronny CMS|http://www.ronny-cms.ru/]]
* [[RoSPORA|http://code.google.com/p/rospora/]]
* [[phpLiterAdmin|http://code.google.com/p/phpliteradmin/]]
* [[Sun Java System Application Server|http://developers.sun.com/appserver/]]
* [[Symfony|http://www.symfony-project.org/]]
* [[4site|http://www.4site.com/]]
* [[WSN Links|http://www.webmastersite.net/]]
* [[WSN Gallery|http://www.webmastersite.net/]]
* [[WSN Knowledge Base|http://www.webmastersite.net/]]
* [[WSN Forum|http://www.webmastersite.net/]]
* [[WSN Classifieds|http://www.webmastersite.net/]]
* [[WSN Directory|http://www.webmastersite.net/]]
* [[WSN Software Directory|http://www.webmastersite.net/]]
* Yamamah
