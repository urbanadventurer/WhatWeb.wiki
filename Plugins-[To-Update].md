### Allocated

These plugins are currently allocated for updating.

** yehgdotnet **

* WWW-Authenticate [ http://www.shodanhq.com/?q=upgrade%3A ]
* juniper netscreen  
    - add url_admin (/dana-na/auth/url_admin/welcome.cgi) - IVE admin URL leakage (there is only one result in google; shodanhq - 0 results)
* [Umbraco CMS](http://umbraco.com/)
   - There's already an Umbraco plugin. The regex could definitely be improved.

____________________________________________________________________________

### Plugin Errors and Crashes

These problems have not yet been allocated to a developer to be resolved.

**HTML elements in the log file**

HTML elements end up in the log file as a result of broken HTTP servers returning HTML source in the HTTP header or with no HTTP headers at all.

You can find a few examples on [[ShodanHQ|http://www.shodanhq.com/]] by searching for:

* `href rackstar`
* `href netapp`
* `href -rackstar -netapp`
* `-HTTP -SIP -FTP -400 html`

These searches can yield some interesting results, for example :

```
$ ./whatweb -p plugins-disabled/http-headers.rb http://194.245.135.17/
http://194.245.135.17/ [200] HTTP-Headers[connection: close,content-type: text/html,date: Tue, 15 Feb 2011 12:32:58 GMT,php warning: include(file:///C|/Dokumente und Einstellungen/Sabine/Anwendungsdaten/Macromedia/Dreamweaver 8/Configuration/ServerConnections/site/werbemittel/includes/application_bottom.php) %5B<a href='function.include'>function.include</a>%5D: failed to open stream: No such file or directory in /home/www/sites/194.245.135.17/site/werbemittel/index.php on line 64, include() %5B<a href='function.include'>function.include</a>%5D: Failed opening 'file:///C|/Dokumente und Einstellungen/Sabine/Anwendungsdaten/Macromedia/Dreamweaver 8/Configuration/ServerConnections/site/werbemittel/includes/application_bottom.php' for inclusion (include_path='.:/usr/local/php5/lib/php') in /home/www/sites/194.245.135.17/site/werbemittel/index.php on line 64,server: Apache/1.3.27 (Linux/SuSE) mod_throttle/3.1.2 mod_ssl/2.8.12 OpenSSL/0.9.6i mod_python/2.7.10 Python/2.3+ PHP/4.3.3 DAV/1.0.3,set-cookie: cookie_test=please_accept_for_session; expires=Thu, 17-Mar-2011 12:32:58 GMT; path=/; domain=abovogmbh.de,transfer-encoding: chunked,x-powered-by: PHP/5.2.6]
```
