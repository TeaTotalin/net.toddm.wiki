## Description

CommFramework is a portable, versatile, resilient Communications Framework.  It provides robust support for failure retry and tolerance to poor network quality.  The framework is configurable and customizable making it suitable for almost any use case from client-side apps to server side use scenarios such as service to service communications, etc.

Some of the features of the framework include:

* Strong Request identity
    * Allows for the prevention of duplicate requests
    * Allows for returning result wait handles to any number of interested parties
    * Very useful as cache keys for result caching, etc.
* Response caching
    * Implemented in a pluggable, extensible way such that all possible persistence stores can be supported
    * Supports common caching mechanisms such as TTL, LRU, etc.
    * Support for common caching related HTTP headers and responses such as "Cache-Control", "ETag", 304 "Not Modified", etc.
* Priority queue of pending requests
    * Implemented in a pluggable, extensible way to support different use cases
    * Default implementation available that guards against starvation and does basic time based promotion
* Graceful recovery from bad network, service outage, etc.
    * Implemented in a pluggable, extensible way to support different use cases
    * Short-term retry for transient network issues
    * Longer-term response based retry (503, 202) with support for "Retry-after" header
* Redirect support for 301, 302, and 303 responses
* GZIP support for both requests and responses
* Analytics support for anticipating on-the-wire cost, request frequencies, etc.
* Support canceling requests

## Design

#### Drawings
<a href="https://raw.githubusercontent.com/TeaTotalin/net.toddm/master/Design/Cache_And_Comm_Framework.png">
![Cache and Comm Framework design image](https://raw.githubusercontent.com/TeaTotalin/net.toddm/master/Design/Cache_And_Comm_Framework.png)
</a>

***

<a href="https://raw.githubusercontent.com/TeaTotalin/net.toddm/master/Design/Request_Lifecycle.png">
![Request Lifecycle design image](https://raw.githubusercontent.com/TeaTotalin/net.toddm/master/Design/Request_Lifecycle.png)
</a>

#### Descriptions

For detailed API documentation see the <a href="http://teatotalin.github.io/net.toddm/JavaDoc/">JavaDoc</a>.
