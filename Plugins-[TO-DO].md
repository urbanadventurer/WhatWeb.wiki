**Note to New Contributors**

This page has been created in an attempt to prevent duplicate plugins from being developed. Please read this **before** writing a plugin.

1. Check for your desired plugin(s) in [[./plugins/|http://github.com/urbanadventurer/WhatWeb/tree/master/plugins/]]
2. Check for them on this page and [[pending|http://github.com/urbanadventurer/WhatWeb/wiki/Plugins-[Pending]/]] page.
3. If you don't find them, add them to this page so that others can see what you'll be doing.
4. Start writing new plugins. Read [[Writing WhatWeb Plugins|https://github.com/urbanadventurer/WhatWeb/wiki/Writing-WhatWeb-Plugins]]
5. Test your plugins well against a wide range of targets - as many different versions as possible.
6. Update this page accordingly by removing what you've written.
7. Submit your new plugins via [[email| horton.nz[at]gmail.com]] or [[forking|http://help.github.com/forking]] the project or via the [[Issues|http://github.com/urbanadventurer/WhatWeb/issues]] page.

____________________________________________________________________________

### Allocated

These applications are currently allocated for fingerprinting and plugin development.

** yehgdotnet **

* [[Symfony|http://www.symfony-project.org/]]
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

```ruby
# Servlet-Engine
def passive
m=[]

# X-Powered-By # ServletExec
m << { :version=>@meta["x-powered-by"].scan(/ServletExec\/([\d\.]+)/) } if @meta["x-powered-by"] =~ /ServletExec\/([\d\.]+)/
# X-Powered-By # Servlet
m << { :string=>"Servlet/"+@meta["x-powered-by"].scan(/Servlet\/([\d\.]+)/) } if @meta["x-powered-by"] =~ /Servlet\/([\d\.]+)/
# X-Powered-By # JSP
m << { :string=>"JSP/"+@meta["x-powered-by"].scan(/JSP\/([\d\.]+)/) } if @meta["x-powered-by"] =~ /JSP\/([\d\.]+)/

m

end
```


** bcoles **

Once CVE Arrays are implemented for reporting I will attempt to write a bash script to take WhatWeb output, search Metasploit for the CVE and parse the URL for exploitation.

* WSN Links
* WSN Gallery
* WSN Knowledge Base
* WSN Forum
* WSN Classifieds
* WSN Directory
* WSN Software Directory
