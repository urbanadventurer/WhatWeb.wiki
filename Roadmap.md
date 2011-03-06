The next release of WhatWeb will be version 0.4.6-stable. There have been a tonne of changes implemented as per the [[Changelog|https://github.com/urbanadventurer/WhatWeb/blob/master/CHANGELOG]], however the following changes are planned before WhatWeb-0.4.6-stable is released.

Note: The roadmap itself is brand new and still under development.

**Issues**

* [[Issue 38|https://github.com/urbanadventurer/WhatWeb/issues/issue/38]] - Custom-Plugin, when defined, is not automatically added to the selected plugins
* [[Issue 39|https://github.com/urbanadventurer/WhatWeb/issues/issue/39]] - Both XML and MagicTree XML output are malformed when appended to an existing log file.

**Updates**

* Update plugin architecture to accept `:offset=>x` in place of `:regexp_offset=>x`. Additionally `:offset=>x` should be optional and default to `:offset=>0` if it is not present. `Progress: 0%`
  * Update all plugins to reflect these changes. `Progress: 0%` - This update is script-able and can be completed at any point in time before the next stable release

**Features**

* All new features intended for version 0.4.6-stable have been implemented
