WhatWeb is cross-platform compatible and works in any Ruby 1.8.x environment including Windows, Mac OSX and Linux.

Get the Source
----------------------

* [[WhatWeb 0.4.7|http://www.morningstarsecurity.com/downloads/whatweb-0.4.7.tar.gz]] - Stable - 5th April 2011
* [[WhatWeb 0.4.8-dev|http://github.com/urbanadventurer/WhatWeb/archives/master]] - Development Build
* [[WhatWeb 0.4.8-dev-unstable|http://github.com/bcoles/WhatWeb/archives/master]] - Unstable Development Build

Source Archive
-------------------
* [[WhatWeb 0.4.7|http://www.morningstarsecurity.com/downloads/whatweb-0.4.7.tar.gz]] - 5th April 2011
* [[WhatWeb 0.4.6|http://www.morningstarsecurity.com/downloads/whatweb-0.4.6.tar.gz]] - 25th March 2011
* [[WhatWeb 0.4.5|http://www.morningstarsecurity.com/downloads/whatweb-0.4.5.tar.gz]] - 17th August 2010
* [[WhatWeb 0.4.4|http://www.morningstarsecurity.com/downloads/whatweb-0.4.4.tar.gz]] - 29th June 2010
* [[WhatWeb 0.4.3|http://www.morningstarsecurity.com/downloads/whatweb-0.4.3.tar.gz]] - 24th May 2010
* [[WhatWeb 0.4.2|http://www.morningstarsecurity.com/downloads/whatweb-0.4.2.tar.gz]] - 30th April 2010
* [[WhatWeb 0.4.1|http://www.morningstarsecurity.com/downloads/whatweb-0.4.1.tar.gz]] - 28th March 2010
* [[WhatWeb 0.4|http://www.morningstarsecurity.com/downloads/whatweb-0.4.tar.gz]] - 14th March 2010
* [[WhatWeb 0.3|http://www.morningstarsecurity.com/downloads/whatweb-0.3.tar.gz]] - 2nd November 2009

Packages
-------------------

Please note that these packages may not be up to date.

* [[WhatWeb-0.4.5-noarch openSUSE package|http://pkgs.org/opensuse-11.2/opensuse-security-i386/whatweb-0.4.5-1.1.noarch.rpm.html]]
* [[WhatWeb-0.4.5 Gentoo package|http://gpo.zugaina.org/net-analyzer/whatweb]]
* [[WhatWeb-0.4.5 FreeBSD package|http://www.freebsd.org/cgi/cvsweb.cgi/ports/security/whatweb/]]
* [[WhatWeb-0.4.6 Fedora package|http://rebus.fedorapeople.org/SRPMS/whatweb-0.4.6-1.fc14.src.rpm]]
* [[WhatWeb Arch Linux packages no longer available|http://aur.archlinux.org/packages.php?ID=35521]]


WhatWeb is bundled with:

* [[BackBox Linux|http://www.backbox.org/public/content/list-security-tools-available-backbox]] (Ubuntu Lucid Flexible Penetration Testing Distribution)
* [[BackTrack|http://www.backtrack-linux.org/forums/tool-requests/2582-whatweb-website-fingerprinting.html]] (The Default Penetration Testing Distribution)
* [[Blackbuntu Linux|http://www.blackbuntu.com/network-mapping]] (Ubuntu Penetration Testing Distribution)
* [[PenToo|https://www.pentoo.ch/pentoo/browser/portage/trunk/net-analyzer/whatweb?rev=1701]] (Gentoo Penetrating Testing Distribution)
* [[Node Zero Linux|http://netinfinity.org/tools]] (Ubuntu Penetration Testing Distribution)

Tutorials
-------------------

Archangel Amael has written a [[quick guide to get Whatweb 0.4.2 going in Backtrack 4|http://archangelamael.blogspot.com/2010/04/install-whatweb-042-in-bt4.html]]

VulnerabilityAssessment.co.uk has written a small guide on [[installing WhatWeb in Ubuntu|http://www.vulnerabilityassessment.co.uk/whatweb.htm]]


Install Ruby
--------------------
If you are using Debian or Ubuntu Linux you can use `apt`.

```bash
sudo apt-get install ruby ruby-dev libopenssl-ruby
```


Optional, Recommended Dependencies
-------------------

WhatWeb degrades gracefully when these dependencies aren't available. Gems are ruby libraries.


**Em-Resolv-Replace**

Greatly improves speed with concurrent DNS resolution. This gem is strongly recommended.

```bash
sudo gem install em-resolv-replace
```

**JSON**

Provides JSON format logging.

```bash
sudo gem install json
```

**MongoDB**

Provides logging to Mongo databases.

```bash
sudo gem install bison
sudo gem install bson_ext
sudo gem install mongo
```

**RChardet**

Character set detection which is required for converting results to UTF-8. This is required for stable logging to MongoDB and JSON.

```bash
sudo gem install rchardet
```

Troubleshooting
-------------------

If you have any trouble ask us for help.

Note:

* WhatWeb is not compatible with Ruby 1.9.
* Colored output is not supported in Windows.
* The `em-resolv-replace` gem is strongly recommended.
