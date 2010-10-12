Suggestions and discussion go here.



Should plugins be categorized?
------------------------
Maybe. i.e.
    javascript libraries for (mootools, jquery, prototype)
    server (IIS/ Apache)
    cgi language (PHP, ASP, CFM)
    CMS (Joomla, Mambo)   / Blogging Platform (wordpress, typepad) 
    statistics (google analytics, quantcast, awstats)

Layers :  	Server, Language, Program, Javascript
Content:	Contact

CMS is a type of Program,
Stats is a type of Javascript or Program


Should :text=> matches be case insensitive?
------------------------
Case insensitive matches are currently done with regex. Regex matches are slower than text matches, however making text matches case insensitive would require changing many of the text matches to regex. For this reason text matches should remain case sensitive.


Option to not display hashes?
------------------------
Hashes are most useful with a large dataset to find similar systems or when manually pentesting. Maybe leave it in

Option to supress 404s?
------------------------
Maybe users should just just grep for 200 or -v 404

Perhaps escape brackets in output?
------------------------
For example, `<title>SMC[231] Console</title>` currently becomes `title[SMC[231] Console]`

Fingerprinting using HTTP headers
------------------------
Fingerprinting using HTTP headers would be much cleaner if shodan style searches could be performed in a similar way to GHDB.

For example, instead of using:
```ruby
server=@meta["server"] if @meta.keys.include?("server")
server=@meta["Server"] if @meta.keys.include?("Server")
                if server =~ /GoAhead-Webs/i
                        m << {:name=>"server string",:string=>server}
                end
```

You could use:

```ruby
# regex style
{:name=>"server string", :shodan=>/[server|Server]+:[\s]*GoAhead-Webs/ },

# or perhaps plain-text style, case insensitive
{:name=>"server string", :shodan=>"Server: GoAhead-Webs/ },
```

The same applies to cookies:

```ruby
m=[]
m << {:name=>"PastVisitor Cookie" } if @meta["set-cookie"] =~ /PastVisitor=[0-9]+.*/
```

becomes:

```ruby
{:name=>"PastVisitor Cookie", :shodan=>/set-cookie:[\s]*PastVisitor=[0-9]+.*/ },
```

I think ShodanHQ has gained enough publicity that using "shodan=>" would make sense. Alternatively you could use "header=>"

I've noted a few plugins where this could be useful:
whatweb-0.4.4$ cat plugins/*.rb | grep -i Shodan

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

Disable user specified plugins using command line option(s)?
------------------------

Aung Khant:

At times, users might want to disable some plugins.

--disable-plugins

This will take lists of plugin separated by commas.
--disable-plugins joomla,mambo


At times, users might want to allow/disable only some plugins of their choice/desired.

--disable-plugins-regexp
 -run-plugins-regexp

This will take plugin by regexp separated by commas

--disable-plugins-regexp cms,blog
 -run-plugins-regexp cms,blog

This is particularly useful when:

- I see a site
- And it looks like blog
- I see whatweb passive mode doesn't show anything
- I want to scan it with aggressive mode
- And I don't want to send huge traffic like Nikto

Then I will run whatweb with  -run-plugins-regexp blog which I expect to scan all blog's aggressive methods


Keywords plugin?
------------------------
NOT meta keywords.

It might be useful to add a keywords plugin for data scraping.

`Keyword[Password], Keyword[Username:bob...], etc`


How should POST data be treated?
------------------------
(2:00:14 PM) Aung Khant: 
I also desire POST request. Some frameworks issue unique error response when we do invalid post request

`:url_post=>'/', :post_data=>'null=null'`

(2:01:38 PM) bcoles:

post can be achieved with custom ruby but it might be worth adding :url_post or :post or something. i'll add it to discussion


Should we also profile app vendors?
------------------------
(1:49:49 PM) Aung Khant: 
should we also profile app vendor? like "site design by ABC Ltd"

(1:50:24 PM) Aung Khant: 
site powered by ??

(1:52:08 PM) bcoles: 
I think so. i've done one of two plugins in the past, but i can't remember what the names were. I've only written plugins for vendors in instances where the vendors use their own custom software

(1:53:12 PM) Aung Khant: 
yes. I think so. then we should do like vendor-ABC.rb ?


Should :html_comments, css, script be implemented as plugin elements or separate plugins?
------------------------

Aung Khant: 
Recently I analyzed web app scanners reason of false positives. I let nikto to run TP-link router. It issues a dozen of XSS when it sees its response in html comments:

```html
<!--Web Server Error Report:<HR>

<H1>Server Error: 501 Not Implemented</H1>

Operating System Error Nr:3997698: <P><HR><H2>File not
found</H2><P><P><HR><H1>/%0a%0a%3Cscript%3Ealert(%5C%22Vulnerable%5C%22)%3C/script%3E.</H1><P>-->
```

So, I hope WhatWeb's :text strips out all those HTML comments?

(1:11:30 PM) bcoles: 
I don't think so. In fact some matches are made with HTML comments

(1:11:53 PM) Aung Khant: 
then we need to refine?

(1:12:40 PM) Aung Khant: 
like :html_comments

(1:13:50 PM) bcoles: 
Maybe. It's not detecting vulnerabilities though, so I don't see text being reflected in HTML comments as an issue. It may be an issue if someone used to run a web app but commented out the link when they changed to another web app.

html_comments might be the way to go. i'll think about it

(1:21:27 PM) Aung Khant: 
yeah. there are times we have/need to look for patterns in

* html comments
* css
* script

(1:21:41 PM) Aung Khant: 
:html_comment, :css, :script will do better

(1:21:54 PM) bcoles: 
they can all be achieved with regex though

(1:22:21 PM) Aung Khant: 
yes for most times. 

(1:22:38 PM) Aung Khant: 
I mean for too general words

(1:22:42 PM) Aung Khant: 
english words

(1:23:01 PM) bcoles: 
do you have an example?

(1:23:03 PM) Aung Khant: 
maybe email address or something like this. 

(1:23:27 PM) Aung Khant: 
such as "script coded by john@thiscms.org"

(1:23:30 PM) bcoles: 
like utf-8?

(1:23:38 PM) Aung Khant: 
"scripts taken from www.xxxx.com"

(1:23:55 PM) Aung Khant: 
such words are too general; sometimes embedded 

(1:24:14 PM) Aung Khant: 
if we look for such words in regexp/text too many false positives will occur

(1:24:52 PM) Aung Khant: 
Those are last choice, when we can't fingerprint an app.

(1:25:14 PM) Aung Khant: 
Some apps might be too hard to fingerprint, hard to tell difference.
