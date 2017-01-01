Language: [en](https://github.com/pluginkollektiv/cachify/wiki/en-Functionality), [de](https://github.com/pluginkollektiv/cachify/wiki/de-Funktionsweise)

Zwar bietet _Cachify_ nicht den Funktionsumfang einiger Monster-Plugins der Branche, das Caching-Plugin erfüllt jedoch den Zweck vollkommen und äußerst zuverlässig. Und das mit sehr minimalen Mitteln und überschaubarem Code. Dadurch bleibt es übersichtlich und schnell.

Was macht also _Cachify_? Ruft ein Besucher eine Blogseite auf, prüft das Cache-Plugin, ob diese Seite bereits im Cache als statischer Quelltext vorliegt. Im Positivfall kommt die zwischengespeicherte Version der Seite zur Ausgabe. Andernfalls befördert die smarte Cache-Lösung den aktuellen Seiteninhalt in den Zwischenspeicher, welcher sich je nach Einstellung in der WordPress-Datenbank, der Server-Festplatte oder im Server-Speicher via APC-Modul befindet. Beim nächsten Aufruf der Seite im Browser würde diese also aus dem Cache eingelesen und direkt an den Browser gesendet.

Der Vorteil der Technik wird schnell klar: Inhalte liegen in statischer Form zur Ausgabe vor und werden nicht erst durch unzählige Datenbankzugriffe und dynamische PHP-Scripte in die Ausgangsform zusammengeführt.

Zusätzlich profitiert auch die Ladezeit der Blogseiten, weil Webseiten prompter vom Server ausgeliefert werden. Im Testlabor konnte _Cachify_ eine Reduzierung der Datenbankabfragen um 80 Prozent und die Ausführungszeit um bis zu 60 Prozent senken. Summa Summarum: Die Datenbank und der Server werden spürbar entlastet.

![Cachify-Ausgabe im Quelltext](https://github.com/pluginkollektiv/assets/blob/master/cachify/images/cachify-cache-vergleich.png)
_Cachify im Einsatz: Plugin-Ausgabe im Quelltext_

**Cache reset: Automatic and manual**

Nach neu angelegten oder modifizierten Beiträgen leert _Cachify_ den kompletten Cache, da nach der Veröffentlichung des Artikels zu viele Veränderungen bzw. Verschiebungen innerhalb der Archivseiten zu erwarten sind. Ein effizienteres Management würde die Komplexität der Cache-Lösung steigern. Ausnahme: Änderungen an Kommentaren bewirken einen Neuaufbau des Cache ausschließlich für die betroffene Blogseite.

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