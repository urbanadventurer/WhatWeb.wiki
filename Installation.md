WhatWeb is cross-platform compatible and works in any Ruby 2.x environment including Windows, Mac OSX and Linux.

Get the Source
----------------------

* [[WhatWeb 0.4.9|https://github.com/urbanadventurer/WhatWeb/archive/v0.4.9.tar.gz]] - Stable - 23rd November 2017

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
* [[WhatWeb-0.4.7 Arch Linux package|https://aur.archlinux.org/packages/whatweb/]]


WhatWeb is bundled with:

* [[Kali Linux|https://tools.kali.org/web-applications/whatweb]] (The Most Popular Penetration Testing Distribution)
* [[BackBox Linux|http://www.backbox.org/public/content/list-security-tools-available-backbox]] (Ubuntu Lucid Flexible Penetration Testing Distribution)
* [[BackTrack|http://www.backtrack-linux.org/forums/tool-requests/2582-whatweb-website-fingerprinting.html]] (Penetration Testing Distribution that was later renamed Kali)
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

For a Fedora-based system you can use `yum` or `dnf` to install the dependencies.

```bash
sudo dnf -y install ruby ruby-dev rubygems
```


Install Dependencies (For Version 0.5.0-dev and later)
--------------------

Install the bundler, the Ruby dependency manager.

```bash
gem install bundler
```

Execute bundler from the WhatWeb source folder to install dependencies defined in *Gemfile*.

```bash
bundle install
```

If you see an error about json gem version 1.8.3, execute the following command.

```bash
bundle update
```




Optional, Recommended Dependencies
-------------------

WhatWeb degrades gracefully when these dependencies aren't available. Gems are ruby libraries.


**MongoDB**

Provides logging to Mongo databases.

```bash
sudo gem install bson
sudo gem install bson_ext
sudo gem install mongo
```

**RChardet**

Language character set detection. This is required for converting results to UTF-8, a dependency of logging to MongoDB. This slows performance.

```bash
sudo gem install rchardet
```

Troubleshooting
-------------------

If you have any trouble ask us for help.

Note:

* WhatWeb is not compatible with Ruby 1.x.
* Colored output is not supported in Windows.
* Colour is designed for terminals with a black background