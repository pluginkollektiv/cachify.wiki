Language: [en](https://github.com/pluginkollektiv/cachify/wiki/en-Settings), [de](https://github.com/pluginkollektiv/cachify/wiki/de-Einstellungen)

Settings are adjustable on the plugin option page according to your wishes and circumstances. After saving the options, the site cache clears and the settings will take effect. Individual plugin options are explained below.

***

### Cache method

There are 4 methods for caching the content available. It should be noted that in the case of _APC_, _Memcached_ and _Hard disk_, various adaptations to server configuration files are necessary (see [here](https://github.com/pluginkollektiv/cachify/wiki/en-Cache-Method)).

* _Database_ is always available.
* _APC_ only with installed <a href="https://en.wikipedia.org/wiki/List_of_PHP_accelerators#Alternative_PHP_Cache_.28APC.29" target="_blank">Alternative PHP Cache</a> from version 3.1.4.
* _Memcached_ when <a href="http://php.net/manual/en/book.memcached.php" target="_blank">Memcached</a> is active on Nginx.
* _Hard disk_ as a caching type can only be used with activated WordPress permalinks.

***

### Cache expiration

The duration of the content in the cache in hours. How it works: If the lifetime of a web page in the cache reaches the time set, this entry is removed from the cache and replaced with more recent content. For CMS websites a number in the monthly range could be worthwhile. A _0_ (zero) means a time unlimited cache. If you use _Hard disk_ as a caching type, this option cann't be considered because of technical reasons.

***

### Cache generation: No cache generation by logged in users

In aktivierter Form sorgt die Checkbox dafür, dass alle Blogleser _ausgenommen eingeloggte und bereits kommentierende Nutzer_ den Cache initialisieren dürfen und die zwischengespeicherte Version einer Blogseite angezeigt bekommen. Praktisch, wenn angemeldete Blog-Autoren und Administratoren beispielsweise die integrierte Admin-Bar oder Editieren-Links im Theme eingeblendet bekommen, die gewiss nicht zum Bestandteil der zwischengespeicherten Cache-Seite werden sollen.

Nicht aktivierte Option bedeutet, angemeldete und kommentierende Nutzer sehen identische Ausgabe der Webseiten wie gewöhnliche Besucher (es wird also nicht unterscheiden und alle sehen alles gleich). Andernfalls dürfen angemeldete und kommentierende Nutzer keine Cache-Variante der Seite erzeugen bzw. ausgeliefert bekommen.

Bei _APC_, _Memcached_ und _Festplatte_ als Caching-Methode muss zusätzlich zur Option eine Anpassung der Server-Systemdatei (_.htaccess_ etc.) vorgenommen werden, siehe [here](https://github.com/pluginkollektiv/cachify/wiki/en-Cache-Method).

***

### Cache generation: Flush the cache at new comments

The activated option will reset the entire cache stock at new comments. Can be useful to keep the dynamic output of the comment count per post on blog pages such as the homepage, archive pages, etc. up-to-date.

This feature is recommended only on smaller projects, where there is rare comment, since otherwise the Cachify cache would have to be rebuilt too often.

***

### Cache exceptions: Post/Page-IDs

Extension of the exception list for individual blog pages. A comma separated list of post and/pr page IDs that should be excluded from the cache.

_Example: 1, 2, 3_

Integrated filter: <a href="https://gist.github.com/sergejmueller/6990637" target="_blank">cachify_skip_cache</a>

***

### Cache exceptions: Browser User-Agents

Extension of the exception list for individual browsers. Comma-separated list of the <a href="http://de.wikipedia.org/wiki/User_Agent">User Agents</a> (if you want you can only specify the main part of the string) that should be excluded from the cache.

_Example: MSIE 6, Opera_

***

### Cache minify

<a href="http://en.wikipedia.org/wiki/Minification_(programming)">Minification</a> of the browser output. Any unnecessary characters such as breaks and HTML comments are removed from the source code. If the display of the blog page is broken in some parts (eg Adsense advertising banners have disappeared), the option should be completely deactivated or only restricted to HTML.

Integrated filter: _cachify_minify_ignore_tags_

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