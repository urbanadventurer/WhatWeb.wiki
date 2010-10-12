Help
-------------------------

WhatWeb - Next generation web scanner.
Version 0.4.6 by Andrew Horton aka urbanadventurer from Security-Assessment.com
Homepage: http://www.morningstarsecurity.com/research/whatweb

Usage: whatweb [options] <URLs>

<URLs>			Enter URLs or filenames. Use /dev/stdin to pipe HTML directly

--input-file=FILE, -i	Identify URLs found in FILE, eg. -i /dev/stdin

--aggression, -a
            1 passive - on-page
			2 polite - unimplemented
			3 impolite - guess URLs when plugin matches
			(smart, guess a few urls)
			4 aggressive - guess URLs for every plugin
			(guess a lot of urls like nikto)

--recursion, -r		Follow links recursively. Only follows links under the path (default: off)

--depth, -d		Maximum recursion depth (default: 10)

--max-links, -m		Maximum number of links to follow on one page (default: 250)

--spider-skip-extensions Redefine extensions to skip.
			(default: zip,gz,tar,jpg,exe,png,pdf)

--list-plugins, -l	List the plugins

--run-plugins, -p	Run comma delimited list of plugins. Default is all

--info-plugins, -I	Display information for all plugins. Optionally search with keywords in a comma delimited list.

--example-urls, -e	Add example urls for each plugin to the target list

--colour=[WHEN],

--color=[WHEN]		control whether colour is used. WHEN may be 'never', 'always', or 'auto'

--log-full=FILE		Log verbose output

--log-brief=FILE	Log brief, one-line output

--log-xml=FILE		Log XML format

--log-json=FILE		Log JSON format

--log-json-verbose=FILE	Log JSON Verbose format

--log-errors=FILE	Log errors

--user-agent, -U	Identify as user-agent instead of WhatWeb/0.4.6.

--max-threads, -t	Number of simultaneous threads. Default is 25.

--no-redirect		Do not follow HTTP 3xx or meta-refresh redirects 

--proxy			<hostname[:port]> Set proxy hostname and port (default: 8080)

--proxy-user		<username:password> Set proxy user and password

--open-timeout		Time in seconds

--read-timeout		Time in seconds

--wait=SECONDS		Wait SECONDS between connections (combine with threads = 1).

--custom-plugin		Define a custom plugin call Custom,

			Examples: ":text=>'powered by abc'"
			":regexp=>/powered[ ]?by ab[0-9]/"
			":ghdb=>'intitle:abc \"powered by abc\"'"
			":md5=>'8666257030b94d3bdb46e05945f60b42'"
			"{:text=>'powered by abc'},{:regexp=>/abc [ ]?1/i}"

--url-prefix		Add a prefix to target URLs

--url-suffix		Add a suffix to target URLs

--url-pattern		Insert the targets into a URL. Requires --input-file,
			eg. www.example.com/%insert%/robots.txt 

--help, -h		This help

--verbose, -v		Increase verbosity, use twice for debugging.

--version		Display version information.


Example Usage
-------------------------

Using WhatWeb on a handful of websites, standard WhatWeb output is in colour.

$ whatweb slashdot.org reddit.com digg.com http://www.engadget.com/ www.whitehouse.gov

http://www.whitehouse.gov [200] Cookies[d], Drupal, RSSFeed[http://www.whitehouse.gov/opensearch/apachesolr_search], Google-Analytics[GA][10791350], HTTPServer[White House], OpenSearch[http://www.whitehouse.gov/opensearch/apachesolr_search], Title[The White House], MD5[5037c644b2934e3897b751e49fed22ef], Footer-Hash[27c5d9f6ed08701f8d27cbc29c0b1753], Tag-Hash[957e5dc85c5fd75df3981e917365bf64], Header-Hash[6ab220f882680f23982afcd35d28da29]

http://reddit.com [302] HTTPServer[AkamaiGHost], RedirectLocation[http://www.reddit.com/], MD5[d41d8cd98f00b204e9800998ecf8427e], Tag-Hash[d41d8cd98f00b204e9800998ecf8427e]

http://digg.com [302] Cookies[d,traffic_control], HTTPServer[Apache], X-Powered-By[PHP/5.2.9-digg8], UncommonHeaders[x-digg-time,keep-alive], RedirectLocation[/news], Tag-Hash[d41d8cd98f00b204e9800998ecf8427e], MD5[d41d8cd98f00b204e9800998ecf8427e]

http://www.reddit.com/ [200] Cookies[reddit_first], Title[reddit.com: where dreams come true], Google-Analytics[GA][12131688], HTTPServer['; DROP TABLE servertypes; --], RSSFeed[/static/reddit.css?v=979b766d30fcfdef667f67feb1cc72ea], PasswordField[passwd,passwd2], JQuery, MD5[81205b7f2719605325806b1e6c9196e9], Header-Hash[754c4c29dadba9a60ed8c05db7c44819], Tag-Hash[d18d7cd019d7d54e2ccb234875ad2419], Footer-Hash[9086bcb16723f874c9cebdb8497731bb]

http://digg.com/news [200] Cookies[d,traffic_control], X-Powered-By[PHP/5.2.9-digg8], HTML5, HTTPServer[Apache], UncommonHeaders[x-digg-time,keep-alive], Title[Digg                 - The Latest News Headlines, Videos and Images], RSSFeed[http://cdn1.diggstatic.com/img/iphone/icon.63e34426.png], Mobile-Website[Apple iPhone], Tag-Hash[b9e39fdf7d9fc460a3dc3d09ddbbd1a7], MD5[60ae72dd371895711e9873e50d918c96], Header-Hash[6ddd6eeae8ee2ae04a260c724742bf79], Footer-Hash[7a08d0572a2fd995b63b98da3547da36]

http://www.engadget.com/ [200] probably BlogSmithMedia, Cookies[GEO-202_160_48_249], UncommonHeaders[keep-alive], HTTPServer[Apache/2.2], Title[Engadget], RSSFeed[http://www.blogsmithmedia.com/www.engadget.com/media/favicon.ico], PoweredBy[lithium], PasswordField[login-pw,newkey], Mobile-Website[Apple iPhone], MD5[bb16e2f7a2019855a0f16daf9201ce33], Tag-Hash[000596f9ac321916d2fb218855da2354], Header-Hash[40cbd7dad1da86fa8db86b1f67e8c161], Footer-Hash[4c93280680bd3f1bfd5c37439efb9b04]

http://slashdot.org [200] X-Powered-By[Slash 2.005001], Google-Analytics[GA][32013], HTTPServer[Apache/1.3.41 (Unix) mod_perl/1.31-rc4], UncommonHeaders[x-fry,x-varnish,x-xrds-location,slash_log_data], Title[Slashdot - News for nerds, stuff that matters], Mailto[soulskillatslashdotdotorg], RSSFeed[//a.fsdn.com/sd/idlecore-tidied.css?T_2_5_0_303b], PasswordField[upasswd], Tag-Hash[b740b7b0bc46a2f3ff8813ef25a6c5b5], MD5[901702dbfe3f5f86ba4fcad7478b4587], Header-Hash[b7b9e14ea8fb33e711ac1562f91305a9], Footer-Hash[7fafeba5d1d7b9cee5387feed4bf8338]


Verbose Output
-------------------------
./whatweb -v www.morningstarsecurity.com

www.morningstarsecurity.com/ [200]

http://www.morningstarsecurity.com [200] WordPress[3.0.1], Google-API[ajax/libs/jquery/1.3.2/jquery.min.js ], Google-Analytics[GA][791888], HTTPServer[Apache], UncommonHeaders[x-pingback], JQuery[1.4.2], Title[MorningStar Security], MetaGenerator[WordPress 3.0.1], RSSFeed[http://www.morningstarsecurity.com/wp-content/themes/pyrmont-v2-white/style.css], MD5[59f20aef7452702787fff7ec46733501], Tag-Hash[2e45809b1f8a1ecf782757d8dbafbb08], Header-Hash[dba021c0aa225c8eede02c7dcc45b0d8], Footer-Hash[d0efcc9da7c8c45eb1e2ac5b8d5b354e]

Footer-Hash                    => hash (string: d0efcc9da7c8c45eb1e2ac5b8d5b354e)

Google-API                     => google javascript API (version: ajax/libs/jquery/1.3.2/jquery.min.js )

Google-Analytics               => pageTracker = ...UA-123-1231 (string: GA,accounts: 791888)

HTTPServer                     => server string (string: Apache)

Header-Hash                    => hash (string: dba021c0aa225c8eede02c7dcc45b0d8)

JQuery                         => script (version: 1.4.2)

MD5                            => md5 hash of html (string: 59f20aef7452702787fff7ec46733501)

MetaGenerator                  => meta generator tag (string: WordPress 3.0.1)

RSSFeed                        => rss link type, rss link (string: http://www.morningstarsecurity.com/wp-content/themes/pyrmont-v2-white/style.css)

Tag-Hash                       => tag pattern hash (string: 2e45809b1f8a1ecf782757d8dbafbb08)

Title                          => page title (string: MorningStar Security)

UncommonHeaders                => headers (string: x-pingback)

WordPress                      => wp-content (certainty: 75), meta generator tag (version: 3.0.1), Relative /wp-content/ link



Log Output
-------------------------
There are currently 6 types of log output. They are:
	--log-brief=FILE	Log brief, one-line output. Default output.
	--log-full=FILE		Log verbose output (might be removed in future)
	--log-xml=FILE		Log XML format
	--log-json=FILE		Log JSON format
	--log-json-verbose=FILE	Log JSON Verbose format
	--log-errors=FILE	Log errors. This is usually printed to the screen in red.

You can output to multiple logs simultaneously by specifying multiple command line logging options.

**Brief Logging.**

Example usage: whatweb --brief-full b.log digg.com

http://digg.com [200] X-Powered-By[PHP/5.2.9-digg8], Cookies[1337,PHPSESSID,ccc], UncommonHeaders[keep-alive], Title[Digg - The Latest News Headlines, Videos and Images], HTTPServer[Apache], Mailto, Header-Hash[2df7eaaa4480f28013aaf48ae9266b84], MD5[24bc43e698e5d1388e836f5eee094fbe], Footer-Hash[ca2ffbc939969a2246cde196f0fc4841], Div-Span-Structure[828d809947c3c760d41c720c9203993b]

This is one connection per line and is search-able with grep.



**XML Logging**


The XML logging is currently naive and may change. Please contact me if you have suggestions.

Example usage: ./whatweb --log-xml x.log digg.com

Contents of x.log:
	<?xml version="1.0"?><?xml-stylesheet type="text/xml" href="whatweb.xsl"?>
	<log>
	<target>
		<uri>http://digg.com</uri>
		<http-status>302</http-status>
		<plugin>
			<name>Cookies</name>
			<string>d</string>
			<string>traffic_control</string>
		</plugin>
		<plugin>
			<name>HTTPServer</name>
			<string>Apache</string>
		</plugin>
		<plugin>
			<name>MD5</name>
			<string>d41d8cd98f00b204e9800998ecf8427e</string>
		</plugin>
		<plugin>
			<name>RedirectLocation</name>
			<string>/news</string>
		</plugin>
		<plugin>
			<name>Tag-Hash</name>
			<string>d41d8cd98f00b204e9800998ecf8427e</string>
		</plugin>
		<plugin>
			<name>UncommonHeaders</name>
			<string>x-digg-time,keep-alive</string>
		</plugin>
		<plugin>
			<name>X-Powered-By</name>
			<string>PHP/5.2.9-digg8</string>
		</plugin>
	</target>
	<target>
		<uri>http://digg.com/news</uri>
		<http-status>200</http-status>
		<plugin>
			<name>Cookies</name>
			<string>d</string>
			<string>traffic_control</string>
		</plugin>
		<plugin>
			<name>Footer-Hash</name>
			<string>7a08d0572a2fd995b63b98da3547da36</string>
		</plugin>
		<plugin>
			<name>HTML5</name>
		</plugin>
		<plugin>
			<name>HTTPServer</name>
			<string>Apache</string>
		</plugin>
		<plugin>
			<name>Header-Hash</name>
			<string>6ddd6eeae8ee2ae04a260c724742bf79</string>
		</plugin>
		<plugin>
			<name>MD5</name>
			<string>597fa07fcb516ad18711f3b04484080a</string>
		</plugin>
		<plugin>
			<name>Mobile-Website</name>
			<version>Apple iPhone</version>
		</plugin>
		<plugin>
			<name>RSSFeed</name>
			<string>http://cdn1.diggstatic.com/img/iphone/icon.63e34426.png</string>
		</plugin>
		<plugin>
			<name>Tag-Hash</name>
			<string>b9e39fdf7d9fc460a3dc3d09ddbbd1a7</string>
		</plugin>
		<plugin>
			<name>Title</name>
			<string>Digg                 - The Latest News Headlines, Videos and Images</string>
		</plugin>
		<plugin>
			<name>UncommonHeaders</name>
			<string>x-digg-time,keep-alive</string>
		</plugin>
		<plugin>
			<name>X-Powered-By</name>
			<string>PHP/5.2.9-digg8</string>
		</plugin>
	</target>
	</log>
