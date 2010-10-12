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

* \# About 13,446 Shodan results for Server:"AV787 Video Web Server" @ 2010-07-20
* \# About 1,002 Shodan results for Server:BarracudaHTTP @ 2010-07-24
* \# About 1,661 shodan results for printer Server:debut @ 2010-07-22
* \# About 21,276 Shodan results for Server:HP-ChaiSOE ONNECTION @ 2010-07-22
* \# About 189 Shodan results for Server:i-Catcher Console @ 2010-07-20
* \# About 94 Shodan results for Server:webcamXP @ 2010-07-24
* \# About 268 shodan results for Server: Snap Appliance, Inc. @ 2010-07-24
* \# About 543 Shodan results for Server:NetEVI @ 2010-07-22
* \# About 50 SHODAN results for Server:"Observer XT (c) Veo" @ 2010-07-18

