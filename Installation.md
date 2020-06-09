WhatWeb is cross-platform compatible and works in any Ruby 2.x environment including Windows, Mac OSX and Linux.

# Get WhatWeb


## Use WhatWeb in a Linux Security Distribution

The easiest way to get started with WhatWeb is to use it in one of the following Linux distributions.

In Kali Linux just type `whatweb` in the terminal.

* [[Kali Linux|https://tools.kali.org/web-applications/whatweb]] (The Most Popular Penetration Testing Distribution)
* [[BackBox Linux|http://www.backbox.org/public/content/list-security-tools-available-backbox]] (Ubuntu Lucid Flexible Penetration Testing Distribution)
* [[BackTrack|http://www.backtrack-linux.org/forums/tool-requests/2582-whatweb-website-fingerprinting.html]] (Penetration Testing Distribution that was later renamed Kali)
* [[Blackbuntu Linux|http://www.blackbuntu.com/network-mapping]] (Ubuntu Penetration Testing Distribution)
* [[PenToo|https://www.pentoo.ch/pentoo/browser/portage/trunk/net-analyzer/whatweb?rev=1701]] (Gentoo Penetrating Testing Distribution)
* [[Node Zero Linux|http://netinfinity.org/tools]] (Ubuntu Penetration Testing Distribution)

## Download a Release

Visit https://github.com/urbanadventurer/WhatWeb/releases and download the most recent stable release.

Download the release as a ZIP file
```bash
unzip WhatWeb-v0.5.2.zip
cd WhatWeb-0.5.2/
```

Alternatively download the release as a tar.gz file
```bash
tar -zxvf WhatWeb-v0.5.2.tar.gz
cd WhatWeb-0.5.2/
```

## Get the latest development version

```bash
git clone https://github.com/urbanadventurer/WhatWeb.git
cd WhatWeb/
```

# Install Dependencies

## Install using the Makefile

This will install WhatWeb system wide under Linux or macOS.
```bash
make install
```

## Install Manually

Install the bundler, the Ruby dependency manager.

```bash
gem install bundler
```

Update Bundler

```bash
bundle update
```

Execute bundler from the WhatWeb source folder to install dependencies defined in *Gemfile*.

```bash
bundle install
```

WhatWeb should be installed in your local folder
```bash
./whatweb --version
```

## Install Ruby

It is possible you need to install ruby first.

If you are using Debian or Ubuntu Linux you can use `apt`. These instructions haven't been checked for recent versions of Ubuntu or Ruby. Please provide feedback.

```bash
sudo apt install ruby ruby-dev libopenssl-ruby
```

For a Fedora-based system you can use `yum` or `dnf` to install the dependencies.

```bash
sudo dnf -y install ruby ruby-dev rubygems
```


## Optional Dependencies

WhatWeb degrades gracefully when these dependencies aren't available. 

### MongoDB

Provides logging to Mongo databases.

```bash
sudo gem install bson
sudo gem install bson_ext
sudo gem install mongo
```

### RChardet

Language character set detection. This is required for converting results to UTF-8, a dependency of logging to MongoDB. 
⚠️ This feature slows performance ⌛ 

```bash
sudo gem install rchardet
```


# Tutorials

There are many tutorials on how to use WhatWeb on YouTube.

[[WhatWeb on tools.kali.org|https://tools.kali.org/web-applications/whatweb]]

[[whatweb – Tool to Discover Security Vulnerabilities With Your Web Application|https://kalilinuxtutorials.com/whatweb/]]

Archangel Amael has written a [[quick guide to get Whatweb 0.4.2 going in Backtrack 4|http://archangelamael.blogspot.com/2010/04/install-whatweb-042-in-bt4.html]]

VulnerabilityAssessment.co.uk has written a small guide on [[installing WhatWeb in Ubuntu|http://www.vulnerabilityassessment.co.uk/whatweb.htm]]


# Historic Source Archive

More recent versions are available on https://github.com/urbanadventurer/WhatWeb/releases

* [[WhatWeb 0.4.7|http://www.morningstarsecurity.com/downloads/whatweb-0.4.7.tar.gz]] - 5th April 2011
* [[WhatWeb 0.4.6|http://www.morningstarsecurity.com/downloads/whatweb-0.4.6.tar.gz]] - 25th March 2011
* [[WhatWeb 0.4.5|http://www.morningstarsecurity.com/downloads/whatweb-0.4.5.tar.gz]] - 17th August 2010
* [[WhatWeb 0.4.4|http://www.morningstarsecurity.com/downloads/whatweb-0.4.4.tar.gz]] - 29th June 2010
* [[WhatWeb 0.4.3|http://www.morningstarsecurity.com/downloads/whatweb-0.4.3.tar.gz]] - 24th May 2010
* [[WhatWeb 0.4.2|http://www.morningstarsecurity.com/downloads/whatweb-0.4.2.tar.gz]] - 30th April 2010
* [[WhatWeb 0.4.1|http://www.morningstarsecurity.com/downloads/whatweb-0.4.1.tar.gz]] - 28th March 2010
* [[WhatWeb 0.4|http://www.morningstarsecurity.com/downloads/whatweb-0.4.tar.gz]] - 14th March 2010
* [[WhatWeb 0.3|http://www.morningstarsecurity.com/downloads/whatweb-0.3.tar.gz]] - 2nd November 2009


# Linux Distribution Packages

Please note that these packages are not up to date.

* [[WhatWeb-0.4.5-noarch openSUSE package|http://pkgs.org/opensuse-11.2/opensuse-security-i386/whatweb-0.4.5-1.1.noarch.rpm.html]]
* [[WhatWeb-0.4.5 Gentoo package|http://gpo.zugaina.org/net-analyzer/whatweb]]
* [[WhatWeb-0.4.5 FreeBSD package|http://www.freebsd.org/cgi/cvsweb.cgi/ports/security/whatweb/]]
* [[WhatWeb-0.4.6 Fedora package|http://rebus.fedorapeople.org/SRPMS/whatweb-0.4.6-1.fc14.src.rpm]]
* [[WhatWeb-0.4.7 Arch Linux package|https://aur.archlinux.org/packages/whatweb/]]

