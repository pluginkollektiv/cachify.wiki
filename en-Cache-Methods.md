Language: [[en|en Cache Methods]], [[de|de Caching Methoden]]

# not finished!!!

_Cachify_ can manage the web page cache using 4 different cache techniques: database, APC, memcached (Nginx only) and hard disk. In the following, necessary adjustments to server system files are described in detail.

### Table of contents:
* [[Database|en Cache Methods#database]]
* [[APC (Alternative PHP Cache)|en Cache Methods#apc alternative php cache]]
* [[Memcached (Nginx only)|en Cache Methods#memcached nginx only]]
* [[Hard disk (HDD Cache)|en Cache Methods#hard disk hdd cache]]
* [[Control of cache empties for article updates|en Cache Methods#control of cache empties for article updates]]
* [[Worth knowing|en Cache Methods#worth knowing]]
* [[Browser cache usage|en Cache Methods#browser cache usage]]
* [[robots.txt adjustion|en Cache Methods#robotstxt adjustion]]
* [[Cache emptying from third-party applications|en Cache Methods#cache emptying from third-party applications]]
* [[Additional links with analyzes|en Cache Methods#additional links with analyzes]]

***

### Database
No system file extension required.

***

### APC (Alternative PHP Cache)

***

### Memcached (Nginx only)

***

### Hard disk (HDD Cache)

Ist die _Festplatte_ als Aufbewahrungsort für Cache ausgewählt, legt _Cachify_ die generierten HTML-Ansichten der angeforderten Blogseiten auf der HDD des Webservers ab – pro Webseite eine HTML-Datei. Der Server übernimmt dabei die Umleitung auf die zuständige Cache-Datei. Der Start des PHP-Interpreters entfällt dabei gänzlich und sorgt somit für einen zusätzlichen Performance-Schub.

Bevor die Option in Cachify-Einstellungen ausgewählt ist, gehört im WordPress-Verzeichnis wp-content ein neuer Ordner namens cache mit 777 als Rechte angelegt (später gern auch kleiner, wenn die Funktionsweise des Plugins nicht beeinträchtigt wird). Existiert dieser Pfad bereits, sind nur die Berechtigungen zu kontrollieren. Das Plugin wird zwar versuchen, den Ordner selbst zu erzeugen, doch im Fehlerfall würde das Skript mit einem Hinweis aussteigen. Aus diesem Grund lieber vorsorgen.

Die Vermittlung zwischen dem Seitenaufruf im Browser und der existierenden Cache-Datei steuert der Webserver: Apache oder Nginx. Entsprechend gehört diese Aufgabe an den Server delegiert. Dies geschieht durch eine Erweiterung der Apache-Datei _.htaccess_ oder der [Nginx-Konfigurationsdatei](http://playground.ebiene.de/nginx-wordpress-optimieren/). Beispiele für Implementierungen folgen weiter unten.

Zusätzlich zu einer HTML-Variante der Webseiten fertigt _Cachify_ eine GZIP-komprimierte Version an. Der Server greift auf die komprimierte Datei zurück und verzichtet dabei auf die eigene, zeitaufwändige Kompression der Inhalte. Man spart dabei CPU-Last, da Dateien bereits (vor)komprimiert sind.

Erweiterung der _.htaccess_ (Apache) (https://gist.github.com/sergejmueller/2027249#file-htaccess)

```
# BEGINN CACHIFY
<IfModule mod_rewrite.c>
    # ENGINE ON
    RewriteEngine On

    # GZIP FILE
    <IfModule mod_mime.c>
        RewriteCond %{REQUEST_URI} /$
        RewriteCond %{REQUEST_URI} !^/wp-admin/.*
        RewriteCond %{REQUEST_METHOD} !=POST
        RewriteCond %{QUERY_STRING} =""
        RewriteCond %{HTTP_COOKIE} !(wp-postpass|wordpress_logged_in|comment_author)_
        RewriteCond %{HTTP:Accept-Encoding} gzip
        RewriteCond %{DOCUMENT_ROOT}/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html.gz -f
        RewriteRule ^(.*) /wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html.gz [L]

        AddType text/html .gz
        AddEncoding gzip .gz
    </IfModule>

    # HTML FILE
    RewriteCond %{REQUEST_URI} /$
    RewriteCond %{REQUEST_URI} !^/wp-admin/.*
    RewriteCond %{REQUEST_METHOD} !=POST
    RewriteCond %{QUERY_STRING} =""
    RewriteCond %{HTTP_COOKIE} !(wp-postpass|wordpress_logged_in|comment_author)_
    RewriteCond %{DOCUMENT_ROOT}/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html -f
    RewriteRule ^(.*) /wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html [L]
</IfModule>
# END CACHIFY
```

_.htaccess_-Erweiterung für Seiten die sowohl unter `http` als auch `https` erreichbar sind: (https://gist.github.com/mcguffin/31f80070d631d56da23cefb4ef1b6649)

_Hinweise zu .htaccess Anpassungen_

* Innerhalb der _.htaccess_ besitzt die obige Erweiterung eine höhere Priorität und muss daher oberhalb der WordPress Rewrite-Regeln (markiert meist durch _# BEGIN WordPress … # END WordPress_) platziert werden.
* Einige (wenige) Hoster (domainFACTORY und 1und1 gehören dazu) stellen die Apache-Variable _%{DOCUMENT_ROOT}_ nicht zur Verfügung. Das führt zu einem unvollständigen Datei-Pfad. In solchen Fällen bitte den Document-Pfad manuell (statt Variable) voranstellen, siehe Anleitung [DOCUMENT_ROOT in .htaccess durch Serverpfad ersetzen](http://domainhostinfo.de/so-funktioniert-cachify-auch-bei-domainfactory/).
* Änderungen an der Datei _.htaccess_ können nicht vorgenommen werden, wenn PHP als _fcgi_ ausgeführt wird.
* Kommt es teilweise zu fehlerhaften Weiterleitungen innerhalb des Blogs, so kann die [Abschaltung](https://gist.github.com/sergejmueller/5398965) des _Apache Content Cache_ Abhilfe schaffen.
* Ist in WordPress das WPTouch-Plugin (oder ein anderes Mobile-Plugin) installiert, müssen RewriteRules erweitert werden, siehe [Gist](https://gist.github.com/sergejmueller/a15b7377fde8453893f3).

_Erweiterung der Nginx-Konfigurationsdatei_ (https://gist.github.com/sergejmueller/1939164#file-gistfile1-nginxconf)
```
## GZIP
gzip_static on;
 
## CHARSET
charset utf-8;
 
## INDEX LOCATION
location / {
    if ( $query_string ) {
        return 405;
    }
    if ( $request_method = POST ) {
        return 405;
    }
    if ( $request_uri ~ /wp-admin/ ) {
        return 405;
    }
    if ( $http_cookie ~ (wp-postpass|wordpress_logged_in|comment_author)_ ) {
        return 405;
    }

    error_page 405 = @nocache;

    try_files /wp-content/cache/cachify/${host}${uri}index.html @nocache;
}
 
## NOCACHE LOCATION
location @nocache {
    try_files $uri $uri/ /index.php?$args;
}
 
## PROTECT CACHE
location ~ /wp-content/cache {
    internal;
}
```

_Hinweise zu Nginx-Anpassungen_

* Bei Domains mit FQDN muss statt ${host} die Variable ${http_host} verwendet werden.

#### Allgemeine Hinweise zu Cachify HDD

* Das HDD-Caching in _Cachify_ kann nur bei aktivierten WordPress-Permalinks ausgewählt und genutzt werden. Ein Schrägstrich am Ende des Permalinks wird ebenfalls vorausgesetzt. Für Permalinks ohne Slash am Ende ist die Nutzung eines [speziellen](https://gist.github.com/sergejmueller/5398472) .htaccess-Snippets vonnöten. Der Snippet-Code ersetzt den oben vorgestellten .htaccess-Eintrag.
* Befindet sich der Blog in einem Unterverzeichnis und die dazugehörige _.htaccess_ außerhalb des Blog-Verzeichnisses, gehört der Pfad zum Cache-Ordner angepasst. [Beispiele als Gist](https://gist.github.com/1949056).
* Aus technischen Gründen kann bei dieser Caching-Methode die Plugin-Einstellung _Kein Cache für eingeloggte bzw. kommentierende Nutzer nicht automatisch berücksichtigt werden. Sollen in WordPress angemeldete und kommentierende Nutzer_ ebenfalls die Cache-Version der Blogseiten angezeigt bekommen, müssen im obigen Code die beiden Zeilen mit der Cookie-Abfrage (_RewriteCond %{HTTP_COOKIE}_) einkommentiert werden (Raute davor stellen). Die Option _Kein Cache für eingeloggte bzw. kommentierende Nutzer_ muss dennoch aktiviert bleiben.
* Die eingestellte Cache-Gültigkeitsdauer kann nicht einbezogen werden. Muss der Cache-Bestand in bestimmten Zeitabständen geleert werden, so empfiehlt sich der Aufruf einer präparierten [PHP-Datei](https://gist.github.com/sergejmueller/5412991) per Cronjob.
* Dadurch, dass _Cachify HDD_ auf PHP verzichtet und die WordPress-Ausführung umgeht, können bei dieser Methode keine geplanten WordPress-Beiträge ausgeführt werden. Eine brauchbare Alternative wäre der Aufruf der WordPress-Datei _wp-cron.php_ (zu lokalisieren im Hauptverzeichnis der WordPress-Instanz) mithilfe eines Server-Cronjobs (Hoster fragen) oder eines Dienstleisters wie z.B. _cronjob.de_

***

## Control of cache empties for article updates

The necessary cache drain can be manually controlled when updating articles. Authors can decide whether the entire Cachify cache or only the cache for the affected page should be removed after the article change has been saved - practically if the change made modifications only for one page and has no (optical) effect on the orher pages.

![Cachify Publish-Status](https://github.com/pluginkollektiv/assets/blob/master/cachify/images/cachify-publish-status.png)
_Cachify cache status when updating articles_

Available options in the selection box:

* **Remove Total cache** – Empties the entire Cachify cache
* **Remove Page cache** – Removes only the cache of the article

The selection is only available for already published articles, pages and posttypes. The last selected option is stored user-dependent and preselected the next time the article edit page is accessed.

***

### Worth knowing

Some additional information of the caching plugin.

![Cachify size on the Dashboard](https://github.com/pluginkollektiv/assets/blob/master/cachify/images/cachify-cache-size.png)
Cachify cache size on the Dashboard

***

### Browser cache usage
If desired, the HTML output of the blog pages can also be stored in the browser's cache - for an userdefinied period of time. This technique is suitable if a project has little dynamics (no comments, rare articles, etc.). In such cases, the browser has a local copy of a blog page that expires after a defined time.

For example: For an one-hour browser cache the _.htaccess_ or Nginx server file must be completed as shown in the figure:

_Browser cache in _.htaccess_ (Apache)_
```
<IfModule mod_expires.c>
    <FilesMatch ".(html|html.gz)$">
        ExpiresActive On
        ExpiresDefault "access plus 1 hour"
    </FilesMatch>
</IfModule>
```

_Browser cache with Nginx (placed between error_page and try_files)_
```
expires 1h;
```

***

### robots.txt adjustion
To ensure that Google and other search engines don't index the static contents of the cache folder (otherwise duplicate content), the _robots.txt_ file in the main directory of a WordPress installation should be expanded by disallow the path to the cache file. A _robots.txt_ could be like this:

```
User-agent: *
Disallow: /wp-content/cache/cachify/
Allow: /
```

***

### Cache emptying from third-party applications
If the _Cachify_ cache should be emptied from WordPress third-party applications, executable actions are available within the plugin (_Cachify_ 2.0.3 or higher):

```
if ( has_action('cachify_flush_cache') ) {
    do_action('cachify_flush_cache');
}

if ( has_action('cachify_remove_post_cache') ) {
    do_action('cachify_remove_post_cache', 123); // postID
}
```

***

### Additional links with analyzes
<ul>
<li><a target="_blank" href="https://plus.google.com/+SergejMüller/posts/PAS8tpCWwGd">WordPress performance with Nginx and Cachify</a></li>
<li><a target="_blank" href="https://plus.google.com/+SergejMüller/posts/e1KoVJLtkRb">Cachify DB vs. Cachify HDD</a></li>
<li><a target="_blank" href="https://plus.google.com/+SergejMüller/posts/Fi6n6xXrCgJ">Cachify vs. W3TC</a></li>
<li><a target="_blank" href="https://docs.google.com/spreadsheet/ccc?key=0At9YIpi4_1YZdHV4T0dwT3RKMkJJd1lSN21yZ2lER3c#gid=0">Comparison of Cachify Caching Methods</a></li>
<li><a target="_blank" href="https://plus.google.com/+SergejMüller/posts/ajtUxTbsMfk">Reaction times with and without Cachify APC</a></li>
<li><a target="_blank" href="https://drive.google.com/file/d/0B2Z45oXDddyKTEt0ZlJiaE9rcDQ/edit?usp=sharing">WordPress load with and without Cachify</a></li>
<li><a target="_blank" href="https://plus.google.com/+SergejMüller/posts/JBYm89Meh61">Cachify Memcached vs. Cachify HDD</a></li>
</ul>

***

# Jumping marks
* [[Features|en Features]]
* [[Functionality|en Functionality]]
* [[Settings|en Settings]]
* [[Cache Methods|en Cache Methods]]
* [[Donate|en Donate]]
* [[Download|en Download]]
* [[FAQ|en FAQ]]
* [[Changelog|en Changelog]]