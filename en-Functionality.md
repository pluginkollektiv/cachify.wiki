Language: [en](https://github.com/pluginkollektiv/cachify/wiki/en-Functionality), [de](https://github.com/pluginkollektiv/cachify/wiki/de-Funktionsweise)

Indeed _Cachify_ does not offer the functionality of some industry-specific plug-ins. However the caching plugin does the job perfectly and very reliably. And this with very minimal resources and manageable code. This makes it clear and fast.

So what does _Cachify_ do? If a visitor visits a blog page, the cache plugin checks if this page is already in the cache as a static source code. In the positive case the cached version of the page comes to output. Otherwise, the smart cache solution feeds the current page content to the cache which is depending on the setting located in the WordPress database, the server hard disk or the server memory via the APC module. The next time the page is hitted by a Browser, it would be read from the cache and sent directly to the browser.

The advantage of the technology is quickly clear: Contents are available in static form for output and are not first brought together into output form by countless database accesses and dynamic PHP scripts.

In addition, the loading time of the blog pages also benefits because webpages are delivered directly from the server. In the test lab, _Cachify_ was able to reduce the database queries by 80 percent and the execution time by up to 60 percent. Summa Summarum: The database and the server are noticeably relieved.

![Cachify-Ausgabe im Quelltext](https://github.com/pluginkollektiv/assets/blob/master/cachify/images/cachify-cache-vergleich.png)
_Cachify in use: Plugin output in the source code_

**Cache reset: Automatic and manual**

_Cachify_ empties the entire cache after newly created or modified posts because after the article has been published too many changes or shifts are expected within the archive pages. More efficient management would increase the complexity of the cache solution. Exception: Changes to comments cause a rebuild of the cache exclusively for the affected blog page.

Also in favor of clarity and simplicity of the code, rarely executed element actions such as newly created categories and tags do not encounter a cache refresh. If necessary press the _Cachify_ button _Flush the cachify cache_ (Trash icon) in the admin bar &#8211; the saved cache will be eliminated and the data will be re-indexed. If the Plugin is Multisite-enabled it will empty the cache of all Multisite blogs.

The "Flush the cachify cache" button can be controlled by the plugin's own filter _cachify_user_can_flush_cache_. In the delivery state, all WordPress users with the role _Administrator_ are shown the button and can use it to empty the cache inventory.

![Cachify Adminbar Icon](https://github.com/pluginkollektiv/assets/blob/master/cachify/images/cachify-toolbar-icon.png)
_Flush the cachify cache comfortably in the WordPress Admin Bar_

**Automatic clearing of the cache**

* After publishing new posts
* After publishing new pages
* After publishing new custom post types
* After publishing new sheduled posts (only Cachify DB)
* After updating WordPress
* If you confirm the trash button on the adminbar
* After saving Cachify and wpSEO settings

**&#8211; Internal Exception List** (Areas that are excluded from the cache)

* Password protected pages
* Feeds
* Trackbacks
* Robots
* Previews
* Mobile-themes (WP-Touch, Carrington, Jetpack Mobile)
* Search
* Error pages

**Conclusion**

The dimension of the blogs that use this caching plugin is secondary: the goal is always to reduce the database queries and PHP executions to relieve the server and to boost speed until the page is displayed. As a rule of thumb, the less dynamism and flexibility, the more clever the cache, the faster the web pages.

***

# Jumping marks
* [Features](https://github.com/pluginkollektiv/cachify/wiki/en-Features)
* [Functionality](https://github.com/pluginkollektiv/cachify/wiki/en-Functionality)
* [Settings](https://github.com/pluginkollektiv/cachify/wiki/en-Settings)
* [Cache Method](https://github.com/pluginkollektiv/cachify/wiki/en-Cache-Method)
* [Donate](https://github.com/pluginkollektiv/cachify/wiki/en-Donate)
* [Download](https://github.com/pluginkollektiv/cachify/wiki/en-Download)
* [FAQ](https://github.com/pluginkollektiv/cachify/wiki/en-FAQ)
* [Changelog](https://github.com/pluginkollektiv/cachify/wiki/en-Changelog)