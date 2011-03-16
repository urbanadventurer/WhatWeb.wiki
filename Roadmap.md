The next release of WhatWeb will be version 0.4.6.

Note: The roadmap itself is brand new and still under development.

**Fix Issues**

Resolve these issues:

* [[Issue 38|https://github.com/urbanadventurer/WhatWeb/issues/issue/38]] - Custom-Plugin, when defined, is not automatically added to the selected plugins
* [[Issue 39|https://github.com/urbanadventurer/WhatWeb/issues/issue/39]] - Both XML and MagicTree XML output are malformed when appended to an existing log file.
* [[Issue 40|https://github.com/urbanadventurer/WhatWeb/issues/issue/40]] - Multiple HTTP status codes cause plugins to crash [101, 102, 204, 205, 305]

**Aggression Level Five**

Aggression level 5 will be used for requests which are directly related to compromising the security of a device or service without exploitation.

This includes requests designed to discover weak access controls caused by misconfiguration and requests designed to retrieve information from known information disclosure issues.

* Update Cisco-IOS plugin to determine if the device requires authorization using `/level/[INTEGER]/exec/-` requests
