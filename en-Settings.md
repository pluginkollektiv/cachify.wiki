Language: [en](https://github.com/pluginkollektiv/cachify/wiki/en-Settings), [de](https://github.com/pluginkollektiv/cachify/wiki/de-Einstellungen)

Settings are adjustable on the plugin option page according to your wishes and circumstances. After saving the options, the site cache clears and the settings will take effect. Individual plugin options are explained below.

***

### Cache method

Es sind 4 Methoden für die Zwischenspeicherung der Inhalte verfügbar. Zu beachten ist, dass bei _APC_, _Memcached_ und _Festplatte_ diverse Anpassungen an Server-Konfigurationsdateien notwendig sind (siehe weiter unten).

* _Datenbank_ steht immer zur Verfügung.
* _APC_ nur bei installiertem <a href="http://de.wikipedia.org/wiki/Alternative_PHP_Cache" target="_blank">Alternative PHP Cache</a> ab Version 3.1.4.
* _Memcached_ bei aktivem <a href="http://php.net/manual/en/book.memcached.php" target="_blank">Memcached</a> aufgesetzt auf Nginx.
* _Festplatte_ als Caching-Art kann ausschließlich bei aktivierten WordPress-Permalinks genutzt werden.

***

### Cache expiration

Aufbewahrungsdauer der Inhalte im Cache in Stunden. Funktionsweise: Erreicht die Lebensdauer einer Webseite im Cache den festgelegten Zeitraum, wird dieser Eintrag aus dem Cache entfernt und durch aktuelleren Inhalt ersetzt. Bei CMS-Seiten lohnt sich eine Zahl im Monatsbereich. Eine _0_ (Null) bedeutet einen unbefristet gültigen Cache. Bei _Festplatte_ als Caching-Art kann diese Option aus technischen Gründen nicht berücksichtigt werden.

***

### Cache generation: No cache generation by logged in users

In aktivierter Form sorgt die Checkbox dafür, dass alle Blogleser _ausgenommen eingeloggte und bereits kommentierende Nutzer_ den Cache initialisieren dürfen und die zwischengespeicherte Version einer Blogseite angezeigt bekommen. Praktisch, wenn angemeldete Blog-Autoren und Administratoren beispielsweise die integrierte Admin-Bar oder Editieren-Links im Theme eingeblendet bekommen, die gewiss nicht zum Bestandteil der zwischengespeicherten Cache-Seite werden sollen.

Nicht aktivierte Option bedeutet, angemeldete und kommentierende Nutzer sehen identische Ausgabe der Webseiten wie gewöhnliche Besucher (es wird also nicht unterscheiden und alle sehen alles gleich). Andernfalls dürfen angemeldete und kommentierende Nutzer keine Cache-Variante der Seite erzeugen bzw. ausgeliefert bekommen.

Bei _APC_, _Memcached_ und _Festplatte_ als Caching-Methode muss zusätzlich zur Option eine Anpassung der Server-Systemdatei (_.htaccess_ etc.) vorgenommen werden, siehe dazu Informationen unten.

***

### Cache generation: Flush the cache at new comments

Die aktivierte Option setzt den kompletten Cache-Bestand bei neuen Kommentaren zurück. Kann nützlich sein, um die dynamische Ausgabe der Kommentaranzahl pro Beitrag auf Blogseiten wie die Startseite, Archivseiten, etc. aktuell zu halten.

Die Funktion wird ausschließlich auf kleineren Projekten empfohlen, wo selten kommentiert wird, da der Cachify-Cache andernfalls zu oft neu aufgebaut werden müsste.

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