These problems are currently unfixed.

This is a whatweb error log from scanning much of the Alexa top million websites.
I removed the following types of errors: "bad URI|Timed out exec|Socket error Hostname|Too many redirects|Connection reset by peer|No route to host|Connection refused"

The websites: firstcard.se and izo.cn caused many plugins to crash. For example:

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
*     97 undefined method `[]' for nil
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


Here is a list of plugins and sites that cause them to crash for unknown reasons.

```text
ERROR: Plugin Cookies failed for http://www.d1g.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.dihitt.com.br/. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://www.uptake.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.mynewsdesk.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.wordnik.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.dailymile.com/. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://www.entertainmentearth.com. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://koolinar.ru. comparison of String with nil failed
ERROR: Plugin Cookies failed for https://www.cashu.com/. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://oneforty.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.courseadvisor.com/. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://jobsradar.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://gomiso.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://learnhub.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.kazaa.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.sott.net/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.devex.com/en/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://channels.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.ubuyibuy.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.ziki.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.ziki.com/en. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://userfly.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://winit.womansworldmag.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.jovoto.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.wordans.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://tweetree.com. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://www.heiaheia.com/account. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.zoocasa.com/en/. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://www.juiceinthecity.com/markets/seattle-tacoma/deals. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://peerpong.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.jibe.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.adilitydeal.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.bestinclass.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.bestinclass.com/digital-cameras. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://fantasylingerie.com.au. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.fantasylingerie.com.au/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.dailydealster.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.witze-fun.de/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://sixent.com. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://www.shortform.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.groupsmore.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.fertilityties.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://wildsecrets.com.au. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.wildsecrets.com.au/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.adility.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.obala.net/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.gettherating.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://intersect.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://crystalheadvodka.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://teacherportal.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.secondporch.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://getgrouby.com/seattle. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://shanghai.citymoments.cn/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.snozoneuk.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://rhohub.com. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://www.volksbund.de. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://quiz.quizfest.com/. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://www.sportrabbit.com/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://zwartopwit.com/tabs/home. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.medikamentepreisvergleich.de//. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://qfly.nl. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.trivium.org/board_posts. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://tutor24.ch. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.mylugo.de/. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.qncstore.com/CGI-BIN/LANSAWEB?PROCFUN+WORDPR01+WEBFUNC+M37. undefined method `<=>' for nil:NilClass
ERROR: Plugin Cookies failed for http://koolinar.ru/user/view. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://winit.astrogirlfreebies.com. comparison of String with nil failed
ERROR: Plugin Cookies failed for http://www.rectool.de/. comparison of String with nil failed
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
ERROR: Plugin WWW-Authenticate failed for http://ilsole24ore.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for https://email.nohold.com/exchange. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://9w2000.cn. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://en-bank.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://205.209.140.195. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ltxjob.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://jituanwang.net. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://sylvania.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://205.209.140.195/888.htm. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for https://www.teamcomcast.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://backview.net. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://sc126.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://jk51.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://fashaoxiang.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://geojit.net. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://xiazaiduo.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://health.gov.ir. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://3389hack.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://sapco.ir. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://collaborationhost.net. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://greengazette.co.za. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://cobramall.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ftpgrupocanton.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ftpgrupocanton.com/index.php. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ftpgrupocanton.com/index.php. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ftpgrupocanton.com/index.php. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ftpgrupocanton.com/index.php. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ftpgrupocanton.com/index.php. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ftpgrupocanton.com/index.php. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ftpgrupocanton.com/index.php. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ftpgrupocanton.com/index.php. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ftpgrupocanton.com/index.php. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://66460.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://mobilink.net. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://officialmerchshop.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://gymborebel.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://51ecshop.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for https://web.ttmail.com/epostayonetim. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://136z.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://217.219.123.43. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://xbjob.cn. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for https://www.remax.net/. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://liuxue.net. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://rss.game.tw. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://techlib.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://5maiya.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://gwynedd.gov.uk. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://casaminas.com.br. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://cals.nl. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://chinayz.org. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://topaff.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://028xinyi.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://loweconnect.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://lovepopbag.info. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://aliyeee.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://sageminderdemo.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://eurasianhub.org. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://cadopolis.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://bwatchnetworks.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://210.82.53.46. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://imissyoudear.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://artwe.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://213.190.195.41. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://ordercontrol.net. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://diqiye.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for https://mail.sisohamilton.org/owa. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://119.161.149.220. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://tntpostkantoorzoeker.nl. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for https://myfairmont.com/. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://77xianhua.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://iiisci.org. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://mssinergija.net. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://shuijingzhilian.com.cn. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://pay-intelligent.de. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://247driversafety.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://comparateur-automobiles.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://notaris.nl. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://smart.net.ph/corporate. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://idepa.es. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://demo.vanir.com/Home.aspx. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://lsfyw.net. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://cmfutxt.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://fantasyfootballdraft.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://onix.co.jp. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://netput2100.familydoctor.com.cn/~channel. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://yhwl.net.cn. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://58.61.37.48. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://promoopcion.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://colorweekly.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://221.199.150.103. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://emit.biz. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for https://britishlegion.org.uk/. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://gghappy.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://fuermosi.cn. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://gograph.com. undefined method `[]' for nil:NilClass
ERROR: Plugin WWW-Authenticate failed for http://mi-cang.com. undefined method `[]' for nil:NilClass
```

