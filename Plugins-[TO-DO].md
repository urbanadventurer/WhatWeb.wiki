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

              - [[Symfony|http://www.symfony-project.org/]]
              - [[Swiftlet|http://swiftlet.org/]]
              - [[Helma|http://helma.org/]] (eg, www.pcapr.com)
              - [[Obcommerce|http://www.obcommerce.org/]]
              - [[vTigerCRM|http://www.vtigercrm.com/]]
              - Microsoft Outlook Web Access
              - Microsoft Commerce Server
              - LASAWEB
              - [[evercookie|http://samy.pl/evercookie/]]
              - Proxy-Authenticate
              - cloudflare [by cookie] - http://www.shodanhq.com/?q=__cfduid
              - scanner_traces ( find 32 characters in /scan.txt, /zerodayscan.txt  to see if web site webmaster has used online web scanners)
              - cross-domain (search <allow-access-from domain="*"/> in /crossdomain.xml)
              - WWW-Authenticate [ to be upgraded - http://www.shodanhq.com/?q=upgrade%3A ]
              - X-XSS-Protection 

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

              - Hacker Safe Scans
                            - Identify and differentiate 3rd party hacker safe scan traces and logos
                                      # 6 results for "this website is hacker safe"
                                      - Beyond Security
                                      - IIScan
                                      - Mcfee
                                      - WebSafe Shield
                                      - BBB
                                      - TRUSTe
                                      - TRUST Guard     
                                      - SafeTested
                                      - TO_ADD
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

              * Once CVE Arrays are implemented for reporting I will attempt to write a bash script to take WhatWeb output, search Metasploit for the CVE and parse the URL for exploitation.

              * WSN Links
              * WSN Gallery
              * WSN Knowledge Base
              * WSN Forum
              * WSN Classifieds
              * WSN Directory
              * WSN Software Directory

____________________________________________________


### Unallocated

No-one is currently assigned to write these plugins.


**Web Applications**

Mostly from bugtraq / full-disclosure and exploit-db. Go Go Go. X1

              - [[4site|http://www.4site.com/]]
              - [[ACC IMoveis|http://baixar7.com/download/acc-imoveis-script-php.rar/3d1e7bf4b9]]      `inurl:imoveis.php?id=`
              - Allomani - E-Store
              - AlstraSoft E-Friends
              - Allomani - Super Multimedia
              - AJ Article Persistent
              - AJ HYIP MERIDIAN
              - AJ HYIP PRIME
              - Bilder Upload Script
              - [[BlogBird|http://www.blogbird.nl/]]
              - [[BloofoxCMS|http://bloofox.com/]]
              - BS Auction
              - BS Auto Classifieds 
              - BS Classifieds Ads
              - BS Events Directory
              - BS Scripts Directory
              - [[BaconMap|http://http://baconmap.nmsu.edu/]]
              - [[Django|http://www.djangoproject.com/]]
              - [[DBHcms|http://www.drbenhur.com/]]
              - [[DeluxeBB|http://www.deluxebb.com/]]
              - [[DM Filemanager|http://filemanager.dutchmonkey.com/]]
              - [[DZCP|http://www.dzcp.de/]]
              - [[Ecomat CMS|http://www.ecomat.ch/]]
              - Edgephp Clickbank Affiliate Marketplace
              - [[Energine|http://energine.org/]]
              - [[Entrans|http://entrans.sourceforge.net/]]
              - Expression CMS
              - Free PHP photo gallery script
              - IBM Bladecenter Management
              - iNet Online Community
              - [[infinix|http://sourceforge.net/projects/infinix/]]
              - [[IXXO Cart for Joomla|http://www.php-shop-system.com/]]
              - Lara
              - [[Micro CMS|http://www.micro-cms.com/]]
              - [[MetInfo|http://www.metinfo.cn/]]
              - MyCart
              - [[MyBB|http://www.mybb.com/]]
              - mygamingladder
              - [[Novaboard|http://www.novaboard.net/]]
              - [[NinkoBB|http://ninkobb.com/]]
              - [[OrangeHRM|http://www.orangehrm.com/]]
              - [[Pecio CMS|http://www.pecio-cms.com/]]
              - [[PageDirector CMS|http://www.customerparadigm.com/index/17/pageDirector.php]]
              - Pre Dynamic Institution Web
              - Pre E-Smart Cart
              - Pre Podcast Portal
              - Pre SoftClones Marketing Management System
              - Pre Web Host System
              - Pre Multi-Vendor Shopping Malls
              - [[phpLiterAdmin|http://code.google.com/p/phpliteradmin/]]
              - PTCPay
              - PHPKit
              - [[Pulse CMS|http://pulsecms.com/demo/]]
              - [[Pub-Me CMS|http://www.pub-me.com/]]
              - RapidLeech Scripts
              - [[Ronny CMS|http://www.ronny-cms.ru/]]
              - [[RoSPORA|http://code.google.com/p/rospora/]]
              - [[Simpli Easy (AFC Simple) Newsletter|http://scubadivingcalculators.com/simpli-easy-newsletter.php]]
              - Simple Document Management System
              - [[Simple Forum PHP|http://www.simpleforumphp.com/]] [[demo|http://www.simpleforumphp.com/demo_forum.php]]
              - [[TFTgallery|http://prdownloads.sourceforge.net/tftgallery/]]
              - [[Site2Nite|http://www.site2nite.com/]]
              - [[SugarCRM|http://www.sugarcrm.com/]]
              - [[Tycoon CMS|http://sourceforge.net/projects/tycooncms/]]
              - [[W-Agora|http://www.w-agora.com/en/demos.php]]
              - Wiccle Web Builder CMS / iWiccle CMS Community Builder
              - YPNinc JokeScript
              - YPNinc PHP Realty Script
              - ZeeAdbox
              - ZeeMatri
              - ZeeNetworking
              - zf-cms
              - [[Kandidat CMS|http://www.kan-studio.ru/]]
              - [[MemHT Portal|http://www.memht.com/]]
              - [[Truition|http://www.truition.com]] # 24 results for "powered by Truition" inurl:ExecMacro
              - Angel LMS
              - JBI CMS
              - MiniBB
              - JAF CMS
              - SweetRice CMS
              - eoCMS
              - E-Php Content Management System
              - digiSHOP
              - eLouai's Force Download Script
              - Dolphin
              - Site2Nite Business eListings
              - Digger Solutions Newsletter Open Source
              - Online Work Order System (OWOS) Professional Edition
              - Comrie Software Pay Roll Time Sheet & Punch Card
              - Site2Ntite Vacation Rental (VRBO) Listings
              - Azaronline Design
              - MetInfo
              - [[Seo Panel|http://www.seopanel.in/]]
              - PHPShop


```ruby
# 4 ShodanHQ results for WWW-Authenticate: Basic realm="GoogleDB"
examples %w|
62.241.56.221
62.241.55.220
82.210.35.116
82.210.34.117
|

# Passive #
def passive
    m=[]

    # WWW Authenticate Realm
    m << { :name=> "WWW Authenticate Realm" } if @meta["www-authenticate"] =~ /Basic realm="GoogleDB"/

    m

end
```


**Hardware - Routers**

```ruby

# These device model fingerprints require md5 hashes as the file path is not unique:

{ :model=>'Sitecom WL114', :status=>200, :url=>'/slogo.gif', :certainty=>75 },

{ :model=>'SMC 7004ABR', :status=>200, :url=>'/images/logo.gif', :certainty=>75 },

{ :model=>'Vigor 2600V', :status=>200, :url=>'/images/logo1.jpg', :certainty=>75 },

{ :model=>'Cisco 2600', :status=>200, :url=>'/images/logo.png', :certainty=>75 }
```

The Danish Interpretation Systems (DIS) CU 6005 Central Unit is a powerful microprocessor based control unit designed for the DIS DCS 6000 system. Only one DIS CU 6005 is needed for control of all types of conference units. 

              # 3 results for "dis cu" ext:cfg password @ 2010-09-04
              - 67.217.38.2/attachments/svc/documents/1257915636218.Hub.cfg
              - 67.217.38.2/attachments/svc/documents/1257915666218.spoke1.cfg
              - 67.217.38.2/attachments/svc/documents/1257915687093.spoke2.cfg
              - 67.217.38.2/attachments/svc/documents/1257915718296.spoke2.cfg

More config files at the URLs listed below. Aruba and Nortel plugins have been written already.

              - [[http://www.opus1.com/nac/lv06configs/|http://www.opus1.com/nac/lv06configs/]]
              - [[http://www.opus1.com/nac/lv07configs/|http://www.opus1.com/nac/lv07configs/]]
              - [[http://www.opus1.com/nac/lv08configs/|http://www.opus1.com/nac/lv08configs/]]
              - [[http://www.opus1.com/nac/ny06configs/|http://www.opus1.com/nac/ny06configs/]]


```ruby
# 3361 ShodanHQ results for Server: RomPager WWW-Authenticate: Basic realm="Default Admin.= admin/admin"
# ADSL2+ Router
# Find model info: /status/status_deviceinfo.htm

examples %w|
41.236.245.26
80.179.16.172
212.143.118.102
87.70.164.56
151.21.112.241
217.147.236.230
94.183.122.207
79.41.8.195
85.211.68.166
95.247.64.11
|

# Passive #
def passive
    m=[]

    # HTTP Server and WWW Authenticate Realm
    m << { :name=> "HTTP Server and WWW Authenticate Realm" } if @meta["www-authenticate"] =~ /Basic realm="Default Admin.= admin\/admin"/ and @meta["server"] =~ /RomPager/

    m

end
```


**Web Servers**

From `server:` HTTP header. Separate plugins for ease of maintainability and cleaner output. Plugins for some HTTP Servers have already been written.

See [[ShodanHQ|http://www.shodanhq.com/?q=server%3A]] and [[http-stats.com|http://www.http-stats.com/Web-Server-Software-Full]] for examples.


**Third-Party Addons**

Separate plugins for ease of maintainability and cleaner output.

              - Analytics ( Yahoo ..)
              - CaptCha (Recaptcha, ..etc)
              - Video Players (Youtube, Vimeo, ...etc)
              - Widgets (addthis,..etc)


**Favicon Hashes**

These hashes are from the [[OWASP Favicon Database Project|http://www.owasp.org/index.php/Category:OWASP_Favicon_Database_Project]]

A plugin needs to be written for each one of these apps. Most require additional research however in some cases a plugin already exists and just needs to be updated with the md5 hash.

```ruby
# penguin
{ :url=>"/favicon.ico", :md5=>"6399cc480d494bf1fcd7d16c42b1c11b"  },

# SocialText
{ :url=>"/favicon.ico", :md5=>"506190fc55ceaa132f1bc305ed8472ca"},

# PHPwiki
{ :url=>"/favicon.ico", :md5=>"2cc15cfae55e2bb2d85b57e5b5bc3371" },

# XOOPS cms
{ :url=>"/favicon.ico", :md5=>"389a8816c5b87685de7d8d5fec96c85b" },

# Drupal CMS
{ :url=>"/favicon.ico", :md5=>"e6a9dc66179d8c9f34288b16a02f987e" },

# NetScreen WebUI
{ :url=>"/favicon.ico", :md5=>"f1876a80546b3986dbb79bad727b0374" },

# Netscape 4.1
{ :url=>"/favicon.ico", :md5=>"226ffc5e483b85ec261654fe255e60be" },

# Netscape iPlanet 6.0"
{ :url=>"/favicon.ico", :md5=>"b25dbe60830705d98ba3aaf0568c456a" },

# Netscape 6.0 (AOL)"
{ :url=>"/favicon.ico", :md5=>"41e2c893098b3ed9fc14b821a2e14e73" },

# SunOne 6.1
{ :url=>"/favicon.ico", :md5=>"a28ebcac852795fe30d8e99a23d377c1" },

# Zero byte favicon
{ :url=>"/favicon.ico", :md5=>"d41d8cd98f00b204e9800998ecf8427e" },

# DotNetNuke (http://www.dotnetnuke.com)
{ :url=>"/favicon.ico", :md5=>"5b0e3b33aa166c88cee57f83de1d4e55" },

# Lotus-Domino
{ :url=>"/favicon.ico", :md5=>"7dbe9acc2ab6e64d59fa67637b1239df" },

# Wordpress
{ :url=>"/favicon.ico", :md5=>"fa54dbf2f61bd2e0188e47f5f578f736" },

# Wordpress - obsolete version
{ :url=>"/favicon.ico", :md5=>"6cec5a9c106d45e458fc680f70df91b0" },

# E-zekiel
{ :url=>"/favicon.ico", :md5=>"81ed5fa6453cf406d1d82233ba355b9a" },

# 3-byte invalid favicon: domain sellers"
{ :url=>"/favicon.ico", :md5=>"ecaa88f7fa0bf610a5a26cf545dcd3aa" },

# vBulletin forum
{ :url=>"/favicon.ico", :md5=>"c1201c47c81081c7f0930503cae7f71a" },

# Powered by Reynolds Web Solutions (Car sales CMS)
{ :url=>"/favicon.ico", :md5=>"edaaef7bbd3072a3a0c3fb3b29900bcb" },

```


**Cookies**

These hashes are from [[http://seclists.org/pen-test/2006/Jan/att-210/cookie_fingerprinting.txt|http://seclists.org/pen-test/2006/Jan/att-210/cookie_fingerprinting.txt]]

A plugin needs to be written for each one of these apps. Most require additional research however in some cases a plugin already exists and just needs to be updated with regex for the cookie.

```ruby

# BEA WebLogic (www.bea.com)
if @meta["set-cookie"] =~ WebLogicSession=PLLHV8No5ImB2wUo2mupD49Bdo2HxEXq7OjhAAEl1EP6tMr1KbtI|-2011799079004677001/-1062729195/6/7001/7001/7002/7002/7001/-1|-3433517045111774782/-1062729194/6/7001/7001/7002/7002/7001/-1; path=/

# Sane NetTracker (www.sane.com)
if @meta["set-cookie"] =~ SaneID=213.63.123.42-1018349510644; path=/; expires=Tue, 09-Apr-07 06:51:50 GMT; domain=.sane.com

# Vignette (www.vignette.com)
if @meta["set-cookie"] =~ ssuid=Maxliw00vvM00001fbb6Oxn0wa; path= /; expires=Saturday, 06-Sep-2014 23:50:08 GMT
if @meta["set-cookie"] =~ vgnvisitor=Mawd0M00heY0000~fBiFkE0035; path= /; expires=Saturday, 06-Sep-2014 23:50:08 GMT

# IBM Net.Commerce (www.ibm.com)
if @meta["set-cookie"] =~ SESSION_ID=203363,JdjXE+hB9ph06hBJ4NSD04uHsq/FktC/rNib7MJjNS3jk5fXEK9XBtkAx0zI7NkI; path=/;

# Netscape Enterprise Server (www.sun.com)
if @meta["set-cookie"] =~ NSES40Session=2%253A3e57d375%253Adc59172283a7e72c;path=/;expires=Sat, 22-Feb-2003 20:15:57 GMT

# iPlanet (www.sun.com)
if @meta["set-cookie"] =~ iPlanetUserId=213.23.123.42:29511018555049; EXPIRES=Friday, 31-Dec-2010 23:59:59 GMT; DOMAIN=.iplanet.com; PATH=/

# RealMedia OpenAdStream
if @meta["set-cookie"] =~ RMID=d442af2b3d1ccf30; expires=Fri, 31-Dec-2010 23:59:59 GMT; path=/; domain=.xxxx.net

# Caucho Resin
if @meta["set-cookie"] =~ JSESSIONID=afbx7QRlFZje; path=/

# Jakarta Tomcat/JSERV (jakarta.apache.org/tomcat/)
if @meta["set-cookie"] =~ JSESSIONID=4ah34a8xo1;Path=/

# Roxen Web Server (www.roxen.com)
if @meta["set-cookie"] =~ RoxenUserID=07761bc31df67ae8c4441a89bc7ceed5

# ApacheJServ (java.apache.org/jserv)
if @meta["set-cookie"] =~ JServSessionIdroot=vvni7vxu8n; path=/

# IBM Tivoli Policy Director WebSeal (www.ibm.com)
if @meta["set-cookie"] =~ PD-S-SESSION-ID=2_L7kl8vzZ9b8LMEwpm0PgqqQRIh2ZZakRamBlgvMXqIIAABDZ; Path=/; Secure

# Sun Java System Application Server (Netscape/iPlanet Applicaton Server)
if @meta["set-cookie"] =~ gx_session_id_=f42d0282513ff402; path=/

# OpenMarket/FatWire Content Server (www.fatwire.com)
if @meta["set-cookie"] =~ SS_X_CSINTERSESSIONID=0001P73k2FUEYEU4Ks5TtKxcs2K:vv0b9pej; path=/
if @meta["set-cookie"] =~ CSINTERSESSIONID=0001xquPwAx2NFUFvi7yw-43f35:vv7sdeqs;Path=/

```
