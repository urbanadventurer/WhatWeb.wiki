Suggestions and discussion go here.

------------------------

## Plugins

### Keywords plugin?
NOT meta keywords.

It might be useful to add a keywords plugin for data scraping.

`Keyword[Password], Keyword[Username:bob...], etc`


### Profiling App Vendors

Aung Khant: 
should we also profile app vendor? like "site design by ABC Ltd" or site powered by ??

bcoles:
I've done one or two plugins for app vendors in the past. I've only written plugins for vendors in instances where they use their own custom software.

The [[BlogSmithMedia plugin|http://github.com/urbanadventurer/WhatWeb/blob/master/plugins/blogsmithmedia.rb]] by Andrew Horton serves as an example.

------------------------

## Changes to WhatWeb core

### Direction

Things have been going well. WhatWeb 0.4.5 is a good, stable tool and has earned community recognition.

We've been tearing webpages apart and fingerprinting them piece by piece. We've built plugins for many web applications, client side libraries and HTML elements, but now we have a few important issues to consider regarding WhatWeb's direction.

**Multi-App plugins**

We're at a fork in the road on this one. On one side, we can fingerprint each application individually and write a plugin for each one. On the other we can incorporate many different applications of the same type into one plugin, for example all third party javascript libraries.

This isn't really a design issue so much.

bcoles: I'm in favor of categorizing plugins rather than combining multiple applications into a single plugin. I'd rather see output `Google-Analytics[713526426]` than `Third-Party-Library[Google-Analytics[713526426]]`

An exception would be fingerprinting generic wep apps: admin panels or web backdoors for example. Applications where you're only able to fingerprint generically using subtle clues, such as "/admin/", "/login/" or "?cmd=" in the URL. It doesn't necessarily mean that an admin panel or backdoor are present, but it's a good indication.

**HTML Elements**

We now have numerous plugins which return a file path from the source of an HTML element. For example,

* Meta-Refresh
* Meta-Generator
* Redirect-Location
* (I)Frame
* RSS-Feed
* Mailto
* Title

I can also see the need for a few more:

* Script  - Grab javascript file path
* HTML-Comment  - Sometimes reveals interesting information
* Favicon  - Path and md5 hash in aggressive mode. Useful for plugin development
* Meta-LastModified
* Meta-Author  - data mining
* Anchor-Tags  - data mining - would include mailto links

These types of plugins are great for plugin development, data mining or noticing patterns across networks.

The problem is the WhatWeb output becomes a massive wall of text, even in `--log-brief` mode.

One way around this is by putting these types of plugins in a "plugin development" category and allowing the user to enable/disable certain categories.

Alternatively you could suppress these plugins from the `--log-brief` mode but still write to the log file.

------------------------

### Categories

Should plugins be categorized? If so, should they be layered?:

* Server
* Language
* Program
* Third Party Library

Work in progress.

**HTML Elements**

* (I)Frame
* RSS-Feed
* Meta-Refresh
* Meta-Generator
* Redirect-Location
* Title
* Mailto (technically anchor `<a>` element)

**CMS**

* 1024-CMS.rb
* AdaptCMS.rb
* allinta-CMS.rb
* amiro-CMS.rb
* anecms.rb
* Auto-CMS.rb
* chillyCMS.rb
* CMScontrol.rb
* CMScout.rb
* cmsimple.rb
* CMSQLite.rb
* CMS-WebManager-Pro.rb
* cruxCMS.rb
* cushy-cms.rb
* custom-CMS.rb
* Diferior-CMS.rb
* DiY-CMS.rb
* dotcms.rb
* eazyCMS.rb
* Elxis-CMS.rb
* empireCMS.rb
* EZCMS.rb
* Fidion-CMS.rb
* frog-cms.rb
* HoloCMS.rb
* Hycus-CMS.rb
* iGaming-CMS.rb
* jamm-cms.rb
* LINK-CMS.rb
* Macs-CMS.rb
* mambo.rb
* modx-cms.rb
* movable_type.rb
* netious-cms.rb
* opencms.rb
* Orbis-CMS.rb
* phpwcms.rb
* PithCMS.rb
* pligg-cms.rb
* plone.rb
* Quick.Cms.rb
* rumba-CMS.rb
* runcms.rb
* saurus-cms.rb
* S-CMS.rb
* smodCMS.rb
* subdreamer-cms.rb
* subrion-cms.rb
* syndeoCMS.rb
* syntaxCMS.rb
* TCMS.rb
* Textpattern-CMS.rb
* tomatoCMS.rb
* typepad.rb
* Whizzy-CMS.rb
* xhp-cms.rb
* Zimplit-CMS.rb
* Wordpress

**Vendor**

* blogsmithmedia

**Server**

* generic-server

**Development**

* footer-hash.rb
* header-hash.rb
* tagpattern-hash.rb
* generic-x-powered-by

**Third Party Libraries**

* google-analytics2.rb
* google-analytics.rb
* jquery.rb
* lightbox.rb
* prototype.rb
* quantcast.rb
* scriptaculous.rb

**Datamine**

* Aruba-Mobility-Controller-Config-File
* Warcraft-3-Frozen-Throne-Config-File


------------------------

### Command Line Options


**Suppress 404s**

Maybe users should just just grep for 200 or -v 404

**Follow frames**

Many websites still use frames on intro pages. A --follow-frames option would allow WhatWeb to grab these URLs instead of being stuck trying to fingerprint a HTML frameset.

**Don't display hashes**

Hashes are most useful with a large dataset to find similar systems or when manually pentesting. Maybe leave it in. This works in with categorizing the plugins in that the user could just disable the plugin development/verbose/misc categories.

------------------------

### False positives

False positives are prevalent in GHDB matches which is why they usually match with a certainty of 75.

bcoles: I intend to fix the GHDB matches in the older plugins soon.

Also, Aung Khant has suggested implementing the following match methods to reduce false positives:

* html comments
* css
* script

:html_comment, :css, :script would allow plugin writers to query only these elements which reduces false positives for common phrases such as:

`"script coded by john@thiscms.org"`
`"scripts taken from www.xxxx.com"`

------------------------

### Perhaps escape `[ ]` brackets in output?

For example, `<title>SMC[231] Console</title>` would currently return `Title[SMC[231] Console]` but perhaps the `[ ]` should be escaped with backslashes or URL encoded `Title[SMC%5B231%5D Console]`

------------------------

### Should :text=> matches be case insensitive?

Case insensitive matches are currently done with regex. Regex matches are slower than text matches, however making text matches case insensitive would require changing many of the text matches to regex. For this reason text matches should remain case sensitive.

------------------------

###  Fingerprinting using HTTP headers

Fingerprinting using HTTP headers would be much cleaner if they could be searched in a similar way to GHDB. For example:

**HTTP Servers**

```ruby
server=@meta["server"] if @meta.keys.include?("server")
server=@meta["Server"] if @meta.keys.include?("Server")
                if server =~ /GoAhead-Webs/i
                        m << {:name=>"server string",:string=>server}
                end
```

becomes:

```ruby
{:name=>"server string", :header=>/^Server:[\s]*GoAhead-Webs/i },
```

**Cookies**

```ruby
m=[]
m << {:name=>"PastVisitor Cookie" } if @meta["set-cookie"] =~ /PastVisitor=[0-9]+.*/
```

becomes:

```ruby
{:name=>"PastVisitor Cookie", :header=>/^set-cookie:[\s]*PastVisitor=[0-9]+.*/ },
```

**Test Cases**

```ruby
# About 13,446 Shodan results for Server:"AV787 Video Web Server" @ 2010-07-20
# About 1,002 Shodan results for Server:BarracudaHTTP @ 2010-07-24
# About 1,661 shodan results for printer Server:debut @ 2010-07-22
# About 21,276 Shodan results for Server:HP-ChaiSOE ONNECTION @ 2010-07-22
# About 189 Shodan results for Server:i-Catcher Console @ 2010-07-20
# About 94 Shodan results for Server:webcamXP @ 2010-07-24
# About 268 shodan results for Server: Snap Appliance, Inc. @ 2010-07-24
# About 543 Shodan results for Server:NetEVI @ 2010-07-22
# About 50 SHODAN results for Server:"Observer XT (c) Veo" @ 2010-07-18
```


------------------------

### POST data

How should POST data be treated?

Aung Khant: Some frameworks issue unique error response when we do invalid post request

`:url_post=>'/', :post_data=>'null=null'`

bcoles: post can be achieved with custom ruby but it might be worth adding :url_post or :post or something. I'll add it to discussion

