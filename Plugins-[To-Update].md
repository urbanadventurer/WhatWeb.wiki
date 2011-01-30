### Allocated

These plugins are currently allocated for updating.

** yehgdotnet **

* WWW-Authenticate [ http://www.shodanhq.com/?q=upgrade%3A ]

____________________________________________________________________________

### Plugin Errors and Crashes

These problems have not yet been allocated to a developer to be resolved.

This is a whatweb error log from scanning much of the Alexa top million websites.

The following types of errors have been removed :

* bad URI
* Timed out exec
* Socket error Hostname
* Too many redirects
* Connection reset by peer
* No route to host
* Connection refused

The incidence of error messages is:

```text
*   25517  Socket error Hostname not known
*   6500  Timed out execution expired
*   5253 bad URI(is not URI?)
*   2367  wrong number of arguments (0 for 1)
*   2273 
*   1103  Connection refused - connect(2)
*    795  Too many redirects
*    789  bad URI(is not URI?)
*    732 undefined method `include?' for nil
*    698  Connection reset by peer
*    621  undefined method `data' for nil
*    494  EOF error end of file reached
*    381  No route to host - connect(2)
*    338  Timed out execution expiredhttp
*    184  Logging failed.
*     88 
*     60 <br><br><br><br>
*     56 comparison of String with nil failed
*     42 </html>
*     32 </head>
*     30  wrong header line format
*     29 </head>
*     29  bad argument(expected URI object or URI string)
*     24  wrong number of arguments (0 for 1)http
*     22  Connection reset by peerhttp
*     19 </body>
*     18 ERROR
*     18 <body>
*     17  the scheme http does not accept registry part
*     16 </HTML>
*     16 </html>
*     15 the scheme http does not accept registry part
*     15 <meta http-equiv=
*     15 <body>
*     15 bad URI(absolute but no path)
*     14 </body>
*     13  wrong status line
*     12 undefined method `<=>' for nil
*     11 <meta name=
*     11  EOF error end of file reachedhttp
*     10 private method `scan' called for nil
*     10 <META content=
*     10 </HEAD>
*     10 <!DOCTYPE HTML PUBLIC 
*      9 the scheme chrome does not accept registry part
*      9 </HEAD>
*      8 <script type=
*      8  Connection reset by peer - connect(2)
*      7  Network is unreachable - connect(2)
*      7 <body bgcolor=
*      6  undefined method `+' for nil
*      6  Timed out execution expiredERROR
*      6 <style type=
*      6 <link rel=
*      6 </HTML>
*      6  cannot interpret as DNS name
*      6 <BODY>
*      6 </BODY>
*      6  bad URI(absolute but no path)
*      5  wrong chunk size line
*      5      <script type=
*      5 <script language=
*      5     </noscript>
*      5 <head>
*      5 </div>
*      5 <BODY>
*      4 undefined method `size' for nil
*      4 <script>window.location=
*      4 <P align=center>&nbsp;</P>
*      4 </head></html>
*      4   </HEAD>
*      4  Connection timed out - connect(2)http
*      4  Connection refused - connect(2)http
*      4 </BODY>
*      4   
*      3  wrong number of arguments (0 for 1)ERROR
```

**Broken HTTP Servers**

The websites `firstcard.se` and `izo.cn` cause many plugins to crash. For example:

```text
ERROR: Plugin sX-Shop failed for http://firstcard.se. undefined method `include?' for nil:NilClass
ERROR: Plugin sabros.us failed for http://firstcard.se. undefined method `include?' for nil:NilClass
ERROR: Plugin samPHPweb failed for http://firstcard.se. undefined method `include?' for nil:NilClass
ERROR: Plugin syntaxCMS failed for http://firstcard.se. undefined method `include?' for nil:NilClass
ERROR: Plugin vbPortal failed for http://firstcard.se. undefined method `include?' for nil:NilClass
ERROR: Plugin webbackdoor failed for http://firstcard.se. undefined method `include?' for nil:NilClass
ERROR: Plugin wpQuiz failed for http://firstcard.se. undefined method `include?' for nil:NilClass
ERROR: Plugin xGB failed for http://firstcard.se. undefined method `include?' for nil:NilClass
ERROR: Plugin zFeeder failed for http://firstcard.se. undefined method `include?' for nil:NilClass
http://firstcard.se [204] probably 360-Web-Manager, Aardvark-Topsites-PHP, Cookies[LBSESSIONID], Country[SE], probably DUclassified, probably FluentNET, HTTPServer[WebLogic Server], IP[62.13.0.68], probably JGS-Portal, probably Liferay, maybe PHP-Link-Directory, probably PHP-Shell, probably PHPraid, maybe Squid-Web-Proxy-Cache, probably TCMS, probably Trac, UncommonHeaders[x-squid-error], VSNSLemon, Via-Proxy[1.0 cache-b2.nordea.net:9945 (squid)], probably WoW-Raid-Manager, probably boastMachine, probably phpFreeChat, probably phpPgAdmin, probably phpinfo, probably uPortal
```

The plugins error because `firstcard.se:80` and `izo.cn:80` do not serve HTTP traffic - in fact it stays alive while serving nothing at all :

```text
$ netcat firstcard.se 80
GET / HTTP/1.0


USER * 0 :user

HELO

HELP

?

Q

QUIT
EXIT
LOGIN

^C
```

**HTML elements in the log file**

So how do HTML elements get into the log file?

Like this:

```text
http://vesti.ru ERROR: wrong status line: "<!DOCTYPE HTML PUBLIC \"-//IETF//DTD HTML 2.0//EN\">"
```

and this:

```text
http://ubi.com/US/ ERROR: bad URI(is not URI?): './default.aspx'>

</head>
<body>



</body>
</html>
```

The first is due to a broken HTTP server returning HTML source and no HTTP headers. You can find a few of these on ShodanHQ by searching for `-HTTP -SIP -FTP -400 html`

The second is due to a poor regex on the following two lines in `./whatweb` :

```text
1167: if body =~ /<meta[^>]*http\-equiv[^>]*refresh[^>]*url=([^\"]*)/i
1168: metarefresh=body.scan(/<meta[^>]*http\-equiv[^>]*refresh[^>]*url=([^\"]*)/i)[0].to_s
```

Unless I'm mistaken, the correct regex should be :

```text
1167: if body =~ /<meta[^>]*http\-equiv[^>]*refresh[^>]*url=([^"^']*)[^>]*>/i
1168: metarefresh=body.scan(/<meta[^>]*http\-equiv[^>]*refresh[^>]*url=([^"^']*)[^>]*>/i)[0].to_s
```

or, alternatively :

```text
1167: if body =~ /<meta[\s]+http\-equiv[\s]*=[\s]*['"]?refresh['"]?[^>]+content[\s]*=[^>]*[0-9]+;[\s]*url=['"]?([^"^'^>]+)['"]?[^>]*>/i
1168: metarefresh=body.scan(/<meta[\s]+http\-equiv[\s]*=[\s]*['"]?refresh['"]?[^>]+content[\s]*=[^>]*[0-9]+;[\s]*url=['"]?([^"^'^>]+)['"]?[^>]*>/i)[0].to_s
```

This successfully extracts the URL even when the tag is malformed, such as :

`<meta http-equiv=Refresh content=0;URL='./default.aspx'>`

**Plugin Errors**

Here is a list of plugins and sites that cause them to crash for unknown reasons.

```text
ERROR: Plugin CSS failed for http://kirtsy.com. the scheme https does not accept registry part: youdata_adgets.s3.amazonaws.com (or bad hostname?)
ERROR: Plugin CSS failed for http://www.pe.com/. the scheme https does not accept registry part: youdata_adgets.s3.amazonaws.com (or bad hostname?)
ERROR: Plugin CSS failed for http://www.i4u.com/. the scheme http does not accept registry part: static_1.i4u.com (or bad hostname?)
ERROR: Plugin CSS failed for http://bisnis.com. the scheme http does not accept registry part: 202.158.38.162css (or bad hostname?)
ERROR: Plugin CSS failed for http://thebloggess.com. the scheme https does not accept registry part: youdata_adgets.s3.amazonaws.com (or bad hostname?)
ERROR: Plugin CSS failed for http://eventioz.com. the scheme http does not accept registry part: eventioz_production.s3.amazonaws.com (or bad hostname?)
ERROR: Plugin CSS failed for http://iransportspress.com. the scheme chrome does not accept registry part: skype_ff_toolbar_win (or bad hostname?)
ERROR: Plugin CSS failed for http://www.realufos.net/. the scheme http does not accept registry part: .webs.com (or bad hostname?)
ERROR: Plugin CSS failed for http://godesi.com. the scheme http does not accept registry part: godesi_final (or bad hostname?)
ERROR: Plugin CSS failed for http://www.voitureelectrique.net/. the scheme http does not accept registry part: 2708_voitureelectrique.cachecentric.net (or bad hostname?)
ERROR: Plugin CSS failed for http://smartsituation.com. the scheme http does not accept registry part: smartsituation.comPZ_JQUERY_UI_CSS_URL (or bad hostname?)
ERROR: Plugin CSS failed for http://tntmd.com. the scheme chrome does not accept registry part: skype_ff_toolbar_win (or bad hostname?)
ERROR: Plugin CSS failed for http://www.fumed.com/. the scheme http does not accept registry part: 2708_0001.cachecentric.net (or bad hostname?)
ERROR: Plugin CSS failed for http://consultoriawsipuerto.com. the scheme chrome does not accept registry part: skype_ff_toolbar_win (or bad hostname?)
ERROR: Plugin CSS failed for http://growonline.biz. the scheme chrome does not accept registry part: skype_ff_toolbar_win (or bad hostname?)
ERROR: Plugin CSS failed for http://www.globfreelance.com/. the scheme chrome does not accept registry part: skype_ff_toolbar_win (or bad hostname?)
ERROR: Plugin CSS failed for http://weblite.com.au. the scheme chrome does not accept registry part: skype_ff_toolbar_win (or bad hostname?)
ERROR: Plugin CSS failed for http://www.comparequotes.net.au/. the scheme chrome does not accept registry part: skype_ff_toolbar_win (or bad hostname?)
ERROR: Plugin CSS failed for http://wsimarketingeninternet.com. the scheme chrome does not accept registry part: skype_ff_toolbar_win (or bad hostname?)
ERROR: Plugin CSS failed for http://vashareklama.com. the scheme http does not accept registry part: $site (or bad hostname?)
ERROR: Plugin CSS failed for http://futbolopolis.pl. the scheme http does not accept registry part: futbolopolis.plmodulesmod_jw_srfrtmplcompact (or bad hostname?)
ERROR: Plugin CSS failed for http://tinnitusmasker.com. the scheme chrome does not accept registry part: skype_ff_toolbar_win (or bad hostname?)
ERROR: Plugin CSS failed for http://www.outracoisa.com.br/. the scheme http does not accept registry part: www.outracoisa.com.brMY_THEME_URL (or bad hostname?)
ERROR: Plugin WordPress failed for http://www.ce4arab.com/vba/. the scheme http does not accept registry part: www..com (or bad hostname?)
ERROR: Plugin WordPress failed for http://www.letsmix.com/. the scheme http does not accept registry part: toniumlive_letsmix_blog.s3.amazonaws.com (or bad hostname?)
ERROR: Plugin WordPress failed for http://www.voitureelectrique.net/. the scheme http does not accept registry part: 2708_voitureelectrique.cachecentric.net (or bad hostname?)
ERROR: Plugin WordPress failed for http://www.fumed.com/. the scheme http does not accept registry part: 2708_0001.cachecentric.net (or bad hostname?)
```
