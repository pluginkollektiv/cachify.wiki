Language: [[en|en Cache Methods]], [[de|de Caching Methoden]]

_Cachify_ kann den Webseiten-Cache mithilfe von 4 unterschiedlichen Cache-Techniken verwalten: Datenbank, APC, Memcached (nur unter Nginx) und Festplatte. Nachfolgend werden notwendige Anpassungen an Server-Systemdateien ausführlich beschrieben.

### Inhaltsverzeichnis:
* [[Datenbank|de Caching Methoden#datenbank]]
* [[APC (Alternative PHP Cache)|de Caching Methoden#apc alternative php cache]]
* [[Memcached (nur für Nginx)|de Caching Methoden#memcached nur für nginx]]
* [[Festplatte (HDD Cache)|de Caching Methoden#festplatte hdd cache]]
* [[Steuerung der Cache-Leerung bei Artikel-Updates|de Caching Methoden#steuerung der cache-leerung bei artikel-updates]]
* [[Wissenswertes|de Caching Methoden#wissenswertes]]
* [[Nutzung des Browser-Cache|de Caching Methoden#nutzung des browser-cache]]
* [[Anpassung der robots.txt|de Caching Methoden#anpassung der robotstxt]]
* [[Cache-Leerung aus Drittanwendungen|de Caching Methoden#cache-leerung aus drittanwendungen]]
* [[Weiterführende Links mit Analysen|de Caching Methoden#weiterführende links mit analysen]]

***

### Datenbank
Keine Erweiterung der Systemdatei vonnöten.

***

### APC (Alternative PHP Cache)
Ist APC (3.1.4 oder höher) als PHP-Erweiterung auf dem Server installiert, so steht innerhalb der Plugin-Einstellungen eine entsprechende Option zur Auswahl bereit. Nach der Aktivierung legt _Cachify_ die generierten HTML-Ansichten der aufgerufenen Blogseiten im Cache der PHP-Extension (Shared Memory) ab und benötigt beim Aufruf der Blog-Seiten keinerlei Datenbankanfragen sowie dynamische PHP-Befehle. Beim Abruf der Blogseiten aus dem APC-Cache ist die Reaktions- und Rückgabezeit des Servers überdurchschnittlich schnell.

Für den Zugriff auf den APC-Zwischenspeicher bringt _Cachify_ eine Vermittlungsdatei – liegend unter _plugins/cachify/apc/proxy.php_ – mit. Diese sogenannte Proxy-Datei analysiert den Cache-Vorrat auf die Existenz der aktuell aufgerufenen Webseite, liest den Inhalt im Erfolgsfall ein und sendet ihn direkt an den Browser.

Die Ausgabedateien speichert _Cachify_ in GZIP-komprimierter Form ab, sodass keinerlei Prozesse für zusätzliche GZIP-Komprimierungen und DEFLATE-Vorgänge seitens Webserver notwendig sind. Das Caching-Plugin übernimmt die Kompression und die korrekte Ausgabe an den Server. Prozessor- und Speicherplatz-schonend.

Die Einbindung der Proxy-Datei unterscheidet sich je nach Webserver. Im Grunde handelt es sich um einen _auto_prepend_file_ Aufruf für PHP-Dateien, welcher abhängig vom Hoster und vergebenen Privilegien in _.htaccess_ oder _php.ini_ eingebunden wird.

Beispiel für _.htaccess_ (Apache):

```
<Files index.php>
    php_value auto_prepend_file /absoluter pfad zu/plugins/cachify/apc/proxy.php
</Files>
```

Beispiel für _nginx_-Instanzen:

```
location ~ .php {
    include fastcgi_params;
    fastcgi_pass 127.0.0.1:9000;
    fastcgi_param PHP_VALUE auto_prepend_file=/absoluter pfad zu/plugins/cachify/apc/proxy.php;

    location ~ /wp-admin/ {
        include fastcgi_params;
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_param PHP_VALUE auto_prepend_file=;
    }
}
```

Die Dateieinbindung dieser Art umgeht die zeitraubende Ausführung des nicht ganz “leichten” WordPress-Cores und spart alle Datenbankzugriffe ein. Positiver Nebeneffekt: Der WordPress-Quelltext bleibt unberührt und bleibt somit nach wie vor Upgrade-fähig.

***

### Memcached (nur für Nginx)
In Verbindung mit dem Webserver stellt _Cachify_ eine weitere Caching-Methode zur Verfügung: Memcached. Nach der Auswahl der Plugin-Option (soweit verfügbar) und der Anpassung der Nginx-Konfigurationsdatei glänzt die Technik mit ihrer überragenden Geschwindigkeit, da der Cache vom Plugin im Arbeitsspeicher (RAM) des Servers ablegt und vom Webserver (Nginx) direkt an den Browser ausgeliefert wird.

Geschwinder und unkomplizierter kann eine Cache-Ausliferung nicht funktionieren. Perfektes Zusammenspiel zwischen Webserver und Memcached.

Erweiterung der Nginx-Konfigurationsdatei (https://gist.github.com/sergejmueller/6113816#file-gistfile1-txt)

```
## GZIP
gzip_static on;

## CHARSET
charset utf-8;

## INDEX LOCATION
location / {
	error_page 404 405 = @nocache;﻿
 
	if ( $query_string ) {
		return 405;
	}
	if ( $request_method = POST ) {
		return 405;
	}
	if ( $request_uri ~ "/wp-" ) {
		return 405;
	}
	if ( $http_cookie ~ (wp-postpass|wordpress_logged_in|comment_author)_ ) {
		return 405;
	}

	default_type text/html;
	add_header X-Powered-By Cachify;
	set $memcached_key $host$uri;
	memcached_pass localhost:11211;
}

## NOCACHE LOCATION
location @nocache {
	try_files $uri $uri/ /index.php?$args;
}

```

_Hinweise zu Nginx-Anpassungen_

* Bei Domains mit [FQDN](http://en.wikipedia.org/wiki/Fully_qualified_domain_name) muss die Nginx-Variable $host gegen $http_host getauscht werden.
* Wenn Sie Fehler haben, versuchen Sie bitte `memcached_pass localhost:11211;` zu `memcached_pass 127.0.0.1:11211;` zu ändern. Dies erzwingt IPv4, da einige Server, die ipv4 und ipv6 zulassen, so konfiguriert sind, dass sie memcached nur an ipv4 binden.

#### Warum nur für Nginx?

* Apache bringt keine direkte Verknüpfung zu Memcached mit – ein Umweg über eine PHP-Datei müsste erfolgen (Analog zu _Cachify_ APC), um von dort aus auf Caching-Daten zuzugreifen und auszugeben. Manko: Der PHP-Interpreter wird gestartet und beansprucht zeitintensive Ausführungszeit.
* Die Ausführungszeit verlangsamt sich zusätzlich, da ausgelesene Memcached-Daten vom PHP-Skript zunächst GZIP-komprimiert werden müssten, falls die Kompression auf der Serverebene abgestellt ist.
* Memcache**d** (nicht Memcache) ist auf kaum einem Apache-Webserver installiert. Selbst große Hoster bieten das Modul nicht an, da zuverlässige und Nutzer-separierte Speicherverwaltung nicht sichergestellt werden kann.

Nach zahlreichen Tests und Analysen steht fest, dass die Speicherung der Webseiten in Memcache in Verbindung mit einem Apache-Webserver keinen erwarteten Performance-Gewinn mit sich bringt – _Cachify HDD_ als Caching-Art ist in diesem Fall viel effizienter.

Auf Webservern mit Nginx sieht es ganz anders aus: Nginx ist in der Lage auf den Memcached-Bestand zuzugreifen und komprimiert auszuliefern. Ohne Zwischenschritte und in erwarteter Performance. Das Nginx-Modul [HttpMemcachedModule](http://wiki.nginx.org/HttpMemcachedModule) gehört stets zum Lieferumgang des Webservers (Nginx).

#### Warum kein Memcache?
Die Binary-Implementierung von Memcache (also nicht Memcached) ist extrem fehlerhaft, so dass Daten nicht zuverlässig aufbewahrt werden können.

***

### Festplatte (HDD Cache)
Ist die _Festplatte_ als Aufbewahrungsort für den Cache ausgewählt, legt _Cachify_ die generierten HTML-Ansichten der angeforderten Blogseiten auf der HDD des Webservers ab – pro Webseite eine HTML-Datei. Der Server übernimmt dabei die Umleitung auf die zuständige Cache-Datei. Der Start des PHP-Interpreters entfällt dabei gänzlich und sorgt somit für einen zusätzlichen Performance-Schub.

Bevor die Option in den Cachify-Einstellungen ausgewählt wird, sollte im WordPress-Verzeichnis wp-content ein neuer Ordner namens _cache_ mit 777 als Rechte angelegt werden (später auch gerne restriktiver, falls die Funktionsweise des Plugins nicht beeinträchtigt wird). Existiert dieser Pfad bereits sind nur die Berechtigungen zu kontrollieren. Das Plugin wird zwar versuchen, den Ordner selbst zu anzulegen, doch im Fehlerfall würde das Skript mit einem Hinweis aussteigen. Aus diesem Grund lieber vorsorglich selbst Hand anlegen.

Die Vermittlung zwischen dem Seitenaufruf im Browser und der existierenden Cache-Datei steuert der Webserver: Apache oder Nginx. Entsprechend gehört diese Aufgabe an den Server delegiert. Dies geschieht durch eine Erweiterung der Apache-Datei _.htaccess_ oder der [Nginx-Konfigurationsdatei](http://playground.ebiene.de/nginx-wordpress-optimieren/). Beispiele für Implementierungen folgen weiter unten.

Zusätzlich zu einer HTML-Variante der Webseiten fertigt _Cachify_ eine GZIP-komprimierte Version an. Der Server greift auf die komprimierte Datei zurück und verzichtet dabei auf die eigene, zeitaufwändige Kompression der Inhalte. Man spart dabei CPU-Last, da Dateien bereits (vor)komprimiert sind.

**Eine Beschreibung für nur https und Websites, die sowohl unter https und http erreichbar sind folgt weiter unten.**

Erweiterung der _.htaccess_ (Apache), wenn die Website **nur über http** erreichbar ist: (https://gist.github.com/sergejmueller/2027249#file-htaccess)

```
# BEGINN CACHIFY
<IfModule mod_rewrite.c>
    # ENGINE ON
    RewriteEngine On

    # GZIP FILE
    <IfModule mod_mime.c>
        RewriteCond %{REQUEST_URI} /$
        RewriteCond %{REQUEST_URI} !^/(wp-admin|wp-content/cache)/.*
        RewriteCond %{REQUEST_METHOD} !=POST
        RewriteCond %{QUERY_STRING} =""
        RewriteCond %{HTTP_COOKIE} !(wp-postpass|wordpress_logged_in|comment_author)_
        RewriteCond %{HTTP:Accept-Encoding} gzip
        RewriteCond %{DOCUMENT_ROOT}/pfad zu/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html.gz -f
        RewriteRule ^(.*) /pfad zu/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html.gz [L]

        AddType text/html .gz
        AddEncoding gzip .gz
    </IfModule>

    # HTML FILE
    RewriteCond %{REQUEST_URI} /$
    RewriteCond %{REQUEST_URI} !^/(wp-admin|wp-content/cache)/.*
    RewriteCond %{REQUEST_METHOD} !=POST
    RewriteCond %{QUERY_STRING} =""
    RewriteCond %{HTTP_COOKIE} !(wp-postpass|wordpress_logged_in|comment_author)_
    RewriteCond %{DOCUMENT_ROOT}/pfad zu/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html -f
    RewriteRule ^(.*) /pfad zu/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html [L]
</IfModule>
# END CACHIFY
```

_.htaccess_-Erweiterung für Websites, die sowohl unter **http als auch https** erreichbar sind: (https://gist.github.com/mcguffin/31f80070d631d56da23cefb4ef1b6649)

_Hinweise zu .htaccess Anpassungen_

* Innerhalb der _.htaccess_ besitzt die obige Erweiterung eine höhere Priorität und muss daher oberhalb der WordPress Rewrite-Regeln (markiert meist durch _# BEGIN WordPress … # END WordPress_) platziert werden.
* Ist die Website **nur über SSL/TLS** erreichbar, so muss `/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html` in /wp-content/cache/cachify/**https-**%{HTTP_HOST}%{REQUEST_URI}index.html abgeändert werden.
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

    try_files /wp-content/cache/cachify/https-${host}${uri}index.html /wp-content/cache/cachify/${host}${uri}index.html @nocache;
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

* Bei Domains mit [FQDN](http://en.wikipedia.org/wiki/Fully_qualified_domain_name) muss statt ${host} die Variable ${http_host} verwendet werden.

#### Allgemeine Hinweise zu Cachify HDD

* Das HDD-Caching in _Cachify_ kann nur bei aktivierten WordPress-Permalinks ausgewählt und genutzt werden. Ein Schrägstrich am Ende des Permalinks wird ebenfalls vorausgesetzt. Für Permalinks ohne Slash am Ende ist die Nutzung eines [speziellen](https://gist.github.com/sergejmueller/5398472) .htaccess-Snippets vonnöten. Der Snippet-Code ersetzt den oben vorgestellten .htaccess-Eintrag.
* Befindet sich der Blog in einem Unterverzeichnis und die dazugehörige _.htaccess_ außerhalb des Blog-Verzeichnisses, gehört der Pfad zum Cache-Ordner angepasst. [Beispiele als Gist](https://gist.github.com/1949056).
* Aus technischen Gründen kann bei dieser Caching-Methode die Plugin-Einstellung _Kein Cache-Aufbau durch angemeldete Benutzer_ nicht automatisch berücksichtigt werden. Soll in WordPress _angemeldeten und kommentierenden Nutzern_ ebenfalls die Cache-Version der Blogseiten angezeigt werden, müssen die beiden Zeilen mit der Cookie-Abfrage (_RewriteCond %{HTTP_COOKIE}_) im obigen Code einkommentiert werden (Raute davor stellen). Die Option _Kein Cache-Aufbau durch angemeldete Benutzer_ muss dennoch aktiviert bleiben.
* Die eingestellte Cache-Gültigkeitsdauer kann nicht einbezogen werden. Muss der Cache-Bestand in bestimmten Zeitabständen geleert werden, so empfiehlt sich der Aufruf einer präparierten [PHP-Datei](https://gist.github.com/sergejmueller/5412991) per Cronjob.
* Dadurch, dass _Cachify HDD_ auf PHP verzichtet und die WordPress-Ausführung umgeht, können bei dieser Methode keine geplanten WordPress-Beiträge ausgeführt werden. Eine brauchbare Alternative wäre der Aufruf der WordPress-Datei _wp-cron.php_ (zu lokalisieren im Hauptverzeichnis der WordPress-Instanz) mithilfe eines Server-Cronjobs (Hoster fragen) oder eines Dienstleisters wie z.B. _cronjob.de_.

***

## Steuerung der Cache-Leerung bei Artikel-Updates

Bei der Aktualisierung von Artikeln kann die notwendige Cache-Leerung manuell beeinflusst werden. Autoren können die Entscheidung treffen, ob nach der Speicherung der Artikeländerung der komplette Cachify-Cache oder nur der Cache der betroffenen Seite entfernt werden soll – praktisch, wenn die getätigte Änderung nur die eine Seite betrifft und keinerlei (optische) Auswirkungen auf die restlichen Webseiten haben.

![Cachify Publish-Status](https://github.com/pluginkollektiv/assets/blob/master/cachify/images/cachify-publish-status.png)
_Cachify Cache-Status beim Update der Artikel_

Verfügbare Optionen in der Auswahlbox:

* **Gesamtcache löschen** – leert den gesamten Cachify-Cache
* **Seitencache löschen** – entfernt lediglich den Cache des Artikels

Die Auswahl ist nur bei bereits veröffentlichten Artikeln, Seiten und Post Types zugänglich. Die zuletzt selektierte Option wird Benutzerabhängig  gespeichert und beim nächsten Aufruf der Artikel-Bearbeitungsseite vorausgewählt.

***

### Wissenswertes

Einige Zusatzinformationen für die Arbeit mit dem Caching-Plugin.

![Cachify-Größe auf dem Dashboard](https://github.com/pluginkollektiv/assets/blob/master/cachify/images/cachify-cache-size.png)
Cachify Cache-Größe auf dem Dashboard

***

### Nutzung des Browser-Cache
Auf Wunsch kann die HTML-Ausgabe der Blogseiten zusätzlich im Cache der Browser aufbewahrt werden – für einen frei wählbaren Zeitraum. Diese Technik eignet sich dann, wenn ein Projekt über wenig Dynamik verfügt (keine Kommentare, selten Artikel etc.). In solchen Fällen verfügt der Browser über eine lokale Kopie einer Blogseite, die nach definierter Zeit abläuft.

Für beispielsweise einen einstündigen Browser-Cache muss die _.htaccess_ bzw. Nginx-Serverdatei wie abgebildet komplettiert werden:

_Browser-Cache in _.htaccess_ (Apache)_
```
<IfModule mod_expires.c>
    <FilesMatch ".(html|html.gz)$">
        ExpiresActive On
        ExpiresDefault "access plus 1 hour"
    </FilesMatch>
</IfModule>
```

_Browser-Cache bei Nginx (platziert zwischen error_page und try_files)_
```
expires 1h;
```

***

### Anpassung der robots.txt
Damit Google und andere Suchmaschinen den statischen Inhalt des Cache-Ordners nicht indexieren (führt sonst zum doppelten Content), sollte die im Hauptverzeichnis einer WordPress-Installation befindliche Datei _robots.txt_ erweitert werden, indem der Pfad zum Ordner mit Cache-Dateien gesperrt (disallow) wird. Und so könnte eine _robots.txt_ aussehen:

```
User-agent: *
Disallow: /wp-content/cache/cachify/
Allow: /
```

***

### Cache-Leerung aus Drittanwendungen
Für den Fall, dass der _Cachify_ Cache aus WordPress-Drittanwendungen geleert werden soll, stehen innerhalb des Plugins (ab _Cachify_ 2.0.3) ausführbare Aktionen zur Verfügung:

```
if ( has_action('cachify_flush_cache') ) {
    do_action('cachify_flush_cache');
}

if ( has_action('cachify_remove_post_cache') ) {
    do_action('cachify_remove_post_cache', 123); // postID
}
```

***

### Weiterführende Links mit Analysen
<ul>
<li><a target="_blank" href="https://plus.google.com/+SergejMüller/posts/PAS8tpCWwGd">WordPress-Performance mit Nginx und Cachify</a></li>
<li><a target="_blank" href="https://plus.google.com/+SergejMüller/posts/e1KoVJLtkRb">Cachify DB vs. Cachify HDD</a></li>
<li><a target="_blank" href="https://plus.google.com/+SergejMüller/posts/Fi6n6xXrCgJ">Cachify vs. W3TC</a></li>
<li><a target="_blank" href="https://docs.google.com/spreadsheet/ccc?key=0At9YIpi4_1YZdHV4T0dwT3RKMkJJd1lSN21yZ2lER3c#gid=0">Vergleich der Cachify Caching-Methoden</a></li>
<li><a target="_blank" href="https://plus.google.com/+SergejMüller/posts/ajtUxTbsMfk">Reaktionszeiten mit und ohne Cachify APC</a></li>
<li><a target="_blank" href="https://drive.google.com/file/d/0B2Z45oXDddyKTEt0ZlJiaE9rcDQ/edit?usp=sharing">WordPress-Belastung mit und ohne Cachify</a></li>
<li><a target="_blank" href="https://plus.google.com/+SergejMüller/posts/JBYm89Meh61">Cachify Memcached vs. Cachify Festplatte</a></li>
</ul>

***

# Sprungmarken
* [[Caching Methoden|de Caching Methoden]]
* [[Funktionsweise|de Funktionsweise]]
* [[Einstellungen|de Einstellungen]]
* [[Hooks|de Hooks]]
* [[Häufige Fragen|de Häufige Fragen]]
* [[Funktionen|de Funktionen]]
* [[Download|de Download]]
* [[Unterstützung|de Unterstützung]]
* [[Versionsverlauf|de Versionsverlauf]]