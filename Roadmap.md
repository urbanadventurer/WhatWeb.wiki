The next release of WhatWeb will be version 0.4.6-stable. There have been a tonne of changes implemented as per the [[Changelog|https://github.com/urbanadventurer/WhatWeb/blob/master/CHANGELOG]], however the following changes will need to be implemented before WhatWeb-0.4.6-stable can be released.

Note: The roadmap is brand new and still under development. For the moment it's categorized by different development campaigns.


**Issues**

* [[Issue 36|https://github.com/urbanadventurer/WhatWeb/issues/issue/36]] - `new redirecting broken` error caused by meta refresh regex in ./whatweb
* [[Issue 37|https://github.com/urbanadventurer/WhatWeb/issues/issue/37]] - Matches throwing `TypeError at ./lib/output.rb:36 - can't convert String into Array`
* [[Issue 38|https://github.com/urbanadventurer/WhatWeb/issues/issue/38]] - Custom-Plugin, when defined, is not automatically added to the selected plugins
* [[Issue 39|https://github.com/urbanadventurer/WhatWeb/issues/issue/39]] - XML and MagicTree XML is malformed when appended to a log file

**Sweep and Clear Campaign**

* Update plugin architecture to accept `:offset=>x` in place of `:regexp_offset=>x` and update all plugins to reflect this change.
  * Progress: 0% - This update is script-able and can be completed at any time.
* Update all plugins using `:x=>@body.scan(//)` in `passive` to use the new `:x=>//, :regexp_offset=>x` method in `matches[]`.
  * Progress: ~80% - Approximately 120 plugins remaining.
