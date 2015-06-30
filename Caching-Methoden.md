Wie oben bereits erwähnt, kann _Cachify_ den Webseiten-Cache mithilfe von vier unterschiedlichen Cache-Techniken verwalten: Datenbank, APC, Memcached (nur unter Nginx) und Festplatte. Nachfolgend werden notwendige Anpassungen in Server-Systemdateien ausführlich beschrieben.

### Datenbank
Keine Erweiterung der Systemdatei vonnöten.

### APC (Alternative PHP Cache)
Ist APC (3.1.4 empfohlen) als PHP-Erweiterung auf dem Server installiert, so steht innerhalb der Plugin-Einstellungen eine entsprechende Option zur Auswahl bereit. Nach der Aktivierung legt _Cachify_ die generierten HTML-Ansichten der aufgerufenen Blogseiten im Cache der PHP-Extension (Shared Memory) ab und benötigt beim Aufruf der Blog-Seiten keinerlei Datenbankanfragen sowie dynamische PHP-Befehle. Beim Abruf der Blogseiten aus dem APC-Cache ist die Reaktions- und Rückgabezeit des Servers überdurchschnittlich schnell.

Für den Zugriff auf den APC-Zwischenspeicher bringt _Cachify_ eine Vermittlungsdatei – liegend unter _plugins/cachify/apc/proxy.php_ – mit. Diese sogenannte Proxy-Datei analysiert den Cache-Vorrat auf die Existenz der aktuell aufgerufenen Webseite, liest den Inhalt im Erfolgsfall ein und sendet ihn direkt an den Browser.

Die Ausgabedateien speichert _Cachify_ in GZIP-komprimierter Form ab, sodass keinerlei Prozesse für zusätzliche GZIP-Komprimierungen und DEFLATE-Vorgänge seitens Webserver notwendig sind. Das Caching-Plugin übernimmt die Kompression und die korrekte Ausgabe an den Server. Prozessor- und Speicherplatz-schonend.

Die Einbindung der Proxy-Datei unterscheidet sich je nach Webserver. Im Grunde handelt es sich um einen _auto_prepend_file_ Aufruf für PHP-Dateien, welcher abhängig vom Hoster und vergebenen Privilegien in _.htaccess_ oder _php.ini_ eingebunden wird.

Beispiel für _.htaccess_ (Apache):

`<Files index.php>
    php_value auto_prepend_file /pfad/plugins/cachify/apc/proxy.php
</Files>`

Beispiel für _nginx_-Instanzen:

`location ~ .php {
    include fastcgi_params;
    fastcgi_pass 127.0.0.1:9000;
    fastcgi_param PHP_VALUE auto_prepend_file=/pfad/plugins/cachify/apc/proxy.php;

    location ~ /wp-admin/ {
        include fastcgi_params;
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_param PHP_VALUE auto_prepend_file=;
    }
}`

Die Dateieinbindung dieser Art umgeht die zeitraubende Ausführung des nicht ganz “leichten” WordPress-Cores und spart alle Datenbankzugriffe ein. Positiver Nebeneffekt: Der WordPress-Quelltext bleibt unberührt und bleibt somit nach wie vor Upgrade-fähig.

### Memcached (nur für Nginx)
In Verbindung mit dem Webserver stellt _Cachify_ eine weitere Caching-Methode zur Verfügung: Memcached. Nach der Auswahl der Plugin-Option (soweit verfügbar) und Anpassung der Nginx-Konfigurationsdatei glänzt die Technik mit ihrer überragenden Geschwindigkeit, da der Cache vom Plugin im Arbeitsspeicher (RAM) des Servers ablegt und vom Webserver (Nginx) direkt an den Browser ausgeliefert wird.

Geschwinder und unkomplizierter kann eine Cache-Ausliferung nicht funktionieren. Perfektes Zusammenspiel zwischen Webserver und Memcached.

Erweiterung der Nginx-Konfigurationsdatei
https://gist.github.com/sergejmueller/6113816#file-gistfile1-txt

Hinweise zu Nginx-Anpassungen

    Bei Domains mit FQDN muss die Nginx-Variable $host gegen $http_host getauscht werden.

Warum nur für Nginx?

    Apache bringt keine direkte Verknüpfung zu Memcached mit – ein Umweg über eine PHP-Datei müsste erfolgen (Analog zu _Cachify_ APC), um von dort aus auf Caching-Daten zuzugreifen und auszugeben. Manko: PHP-Interpreter wird gestartet und beansprucht zeitintensive Ausführungszeit.
    Die Ausführungszeit verlangsamt sich zusätzlich, da ausgelesene Memcached-Daten vom PHP-Skript zunächst GZIP-komprimiert werden müssten, falls die Kompression auf der Serverebene abgestellt ist.
    Memcached (nicht Memcache) ist auf kaum einem Apache-Webserver installiert. Selbst große Hoster bieten das Modul nicht an, da zuverlässige und Nutzer-separierte Speicherverwaltung nicht sichergestellt werden kann.

Nach zahlreichen Tests und Analysen steht fest, dass die Speicherung der Webseiten in Memcache in Verbindung mit einem Apache-Webserver keinen erwarteten Performance-Gewinn mit sich bringt – _Cachify_ HDD als Caching-Art ist in diesem Fall viel effizienter.

Auf Webservern mit Nginx sieht es ganz anders aus: Nginx ist in der Lage auf Memcached-Bestand zuzugreifen und komprimiert auszuliefern. Ohne Zwischenschritte und in erwarteter Performance. Das Nginx-Modul HttpMemcachedModule gehört stets zum Lieferumgang des Webservers (Nginx).

Warum kein Memcache?
Die Binary-Implementierung von Memcache (also nicht Memcached) ist extrem fehlerhaft, so dass Daten nicht zuverlässig aufbewahrt werden können.

### Festplatte (HDD Cache)
Ist Festplatte als Aufbewahrungsort für Cache ausgewählt, legt _Cachify_ die generierten HTML-Ansichten der angeforderten Blogseiten auf der HDD des Webservers ab – pro Webseite eine HTML-Datei. Der Server übernimmt dabei die Umleitung auf die zuständige Cache-Datei. Der Start des PHP-Interpreters entfällt dabei gänzlich und sorgt somit für einen zusätzlichen Performance-Schub.

Bevor die Option in Cachify-Einstellungen ausgewählt ist, gehört im WordPress-Verzeichnis wp-content ein neuer Ordner namens cache mit 777 als Rechte angelegt (später gern auch kleiner, wenn die Funktionsweise des Plugins nicht beeinträchtigt wird). Existiert dieser Pfad bereits, sind nur die Berechtigungen zu kontrollieren. Das Plugin wird zwar versuchen, den Ordner selbst zu erzeugen, doch im Fehlerfall würde das Skript mit einem Hinweis aussteigen. Aus diesem Grund lieber vorsorgen.

Die Vermittlung zwischen dem Seitenaufruf im Browser und der existierenden Cache-Datei steuert der Webserver: Apache oder Nginx. Entsprechend gehört diese Aufgabe an den Server delegiert. Dies geschieht durch eine Erweiterung der Apache-Datei _.htaccess_ oder der Nginx-Konfigurationsdatei. Beispiele für Implementierungen folgen weiter unten.

Zusätzlich zu einer HTML-Variante der Webseiten fertigt _Cachify_ eine GZIP-komprimierte Version an. Der Server greift auf die komprimierte Datei zurück und verzichtet dabei auf die eigene, zeitaufwändige Kompression der Inhalte. Man spart dabei CPU-Last, da Dateien bereits (vor)komprimiert sind.

Erweiterung der _.htaccess_ (Apache)
https://gist.github.com/sergejmueller/2027249#file-htaccess

Hinweise zu _.htaccess_ Anpassungen

    Innerhalb der _.htaccess_ besitzt die obige Erweiterung eine höhere Priorität und muss daher oberhalb der WordPress Rewrite-Regeln (markiert meist durch # BEGIN WordPress … # END WordPress) platziert werden.
    Einige (wenige) Hoster (domainFACTORY und 1und1 gehören dazu) stellen die Apache-Variable %{DOCUMENT_ROOT} nicht zur Verfügung. Das führt zu einem unvollständigen Datei-Pfad. In solchen Fällen bitte den Document-Pfad manuell (statt Variable) voranstellen, siehe Anleitung DOCUMENT_ROOT in _.htaccess_ durch Serverpfad ersetzen.
    Änderungen an der Datei _.htaccess_ können nicht vorgenommen werden, wenn PHP als fcgi ausgeführt wird.
    Kommt es teilweise zu fehlerhaften Weiterleitungen innerhalb des Blogs, so kann die Abschaltung des Apache Content Cache Abhilfe schaffen.
    Ist in WordPress das WPTouch-Plugin (oder ein anderes Mobile-Plugin) installiert, müssen RewriteRules erweitert werden, siehe Gist.

Erweiterung der Nginx-Konfigurationsdatei
https://gist.github.com/sergejmueller/1939164#file-gistfile1-nginxconf

Hinweise zu Nginx-Anpassungen

    Bei Domains mit FQDN muss statt ${host} die Variable ${http_host} verwendet werden.

Allgemeine Hinweise zu _Cachify_ HDD

    Das HDD-Caching in _Cachify_ kann nur bei aktivierten WordPress-Permalinks ausgewählt und genutzt werden. Ein Schrägstrich am Ende des Permalinks wird ebenfalls vorausgesetzt. Für Permalinks ohne Slash am Ende ist die Nutzung eines speziellen .htaccess-Snippets vonnöten. Der Snippet-Code ersetzt den oben vorgestellten .htaccess-Eintrag.
    Befindet sich der Blog in einem Unterverzeichnis und die dazugehörige _.htaccess_ außerhalb des Blog-Verzeichnisses, gehört der Pfad zum Cache-Ordner angepasst. Beispiel als Gist.
    Aus technischen Gründen kann bei dieser Caching-Methode die Plugin-Einstellung Kein Cache für eingeloggte bzw. kommentierende Nutzer nicht automatisch berücksichtigt werden. Sollen in WordPress angemeldete und kommentierende Nutzer ebenfalls die Cache-Version der Blogseiten angezeigt bekommen, müssen im obigen Code die beiden Zeilen mit der Cookie-Abfrage (RewriteCond %{HTTP_COOKIE}) einkommentiert werden (Raute davor stellen). Die Option Kein Cache für eingeloggte bzw. kommentierende Nutzer muss dennoch aktiviert bleiben.
    Die eingestellte Cache-Gültigkeitsdauer kann nicht einbezogen werden. Muss der Cache-Bestand in bestimmten Zeitabständen geleert werden, so empfiehlt sich der Aufruf einer präparierten PHP-Datei per Cronjob.
    Dadurch, dass _Cachify_ HDD auf PHP verzichtet und die WordPress-Ausführung umgeht, können bei dieser Methode keine geplanten WordPress-Beiträge ausgeführt werden. Eine brauchbare Alternative wäre der Aufruf der WordPress-Datei wp-cron.php (zu lokalisieren im Hauptverzeichnis der WordPress-Instanz) mithilfe eines Server-Cronjobs (Hoster fragen) oder eines Dienstleisters wie z.B. cronjob.de

***

Steuerung der Cache-Leerung bei Artikel-Updates

Bei der Aktualisierung von Artikeln kann die notwendige Cache-Leerung manuell beeinflusst werden. Bis dato löschte _Cachify_ bei jedem Artikel-Update den gesamten Cache automatisch, um Inhalte mit durchgeführten Änderungen wirklich auf allen Webseiten der WordPress-Website aufzufrischen.

Ab sofort können Autoren die Entscheidung treffen, ob nach der Speicherung der Artikeländerung nun der komplette Cachify-Cache oder nur der Cache der betroffenen Seite entfernt werden soll – praktisch, wenn die getätigte Änderung nur die eine Seite betrifft und keinerlei (optische) Auswirkung auf die restlichen Webseiten haben.

Cachify Publish-Status
Cachify Cache-Status beim Update der Artikel

Verfügbare Optionen in der Auswahlbox:

    Gesamtcache löschen – leert den gesamten Cachify-Cache
    Seitencache löschen – entfernt lediglich den Cache des Artikels

Die Auswahl ist nur bei bereits veröffentlichten Artikeln, Seiten und Post Types zugänglich. Die zuletzt selektierte Option wird Nutzer-abhängig gespeichert und beim nächsten Aufruf der Artikel-Bearbeitungsseite vorausgewählt.
Wissenswertes

Einige Zusatzinformationen für die Arbeit mit dem Caching-Plugin.

Cachify-Größe auf dem Dashboard
Cachify Cache-Größe auf dem Dashboard

### Nutzung des Browser-Cache
Auf Wunsch kann die HTML-Ausgabe der Blogseiten zusätzlich im Cache der Browser aufbewahrt werden – für einen frei wählbaren Zeitraum. Diese Technik eignet sich dann, wenn ein Projekt über wenig Dynamik verfügt (keine Kommentare, selten Artikel etc.). In solchen Fällen verfügt der Browser über eine lokale Kopie einer Blogseite, die nach definierter Zeit abläuft.

Für beispielsweise einen einstündigen Browser-Cache muss die _.htaccess_ bzw. Nginx-Serverdatei wie abgebildet komplettiert werden:

Browser-Cache in _.htaccess_ (Apache)

`<IfModule mod_expires.c>
    <FilesMatch ".(html|html.gz)$">
        ExpiresActive On
        ExpiresDefault "access plus 1 hour"
    </FilesMatch>
</IfModule>`

Browser-Cache bei Nginx (platziert zwischen error_page und try_files)

`expires 1h;`

### Anpassung der robots.txt
Damit Google und andere Suchmaschinen den statischen Inhalt des Cache-Ordners nicht indexieren (führt sonst zum doppelten Content), sollte die im Hauptverzeichnis einer WordPress-Installation befindliche Datei robots.txt erweitert werden, indem der Pfad zum Ordner mit Cache-Dateien gesperrt (disallow) wird. Und so könnte eine robots.txt aussehen:

`User-agent: *
Disallow: /wp-content/cache/cachify/
Allow: /`

### Cache-Leerung aus Drittanwendungen
Für den Fall, dass der _Cachify_ Cache aus WordPress-Drittanwendungen geleert werden soll, stehen innerhalb des Plugins (ab _Cachify_ 2.0.3) ausführbare Aktionen zur Verfügung:

`if ( has_action('cachify_flush_cache') ) {
    do_action('cachify_flush_cache');
}

if ( has_action('cachify_remove_post_cache') ) {
    do_action('cachify_remove_post_cache', 123); // postID
}`

### Weiterführende Links mit Analysen
* WordPress-Performance mit Nginx und Cachify
* Cachify DB vs. Cachify HDD
* Cachify vs. W3TC
* Vergleich der Cachify Caching-Methoden
* Reaktionszeiten mit und ohne Cachify APC
* WordPress-Belastung mit und ohne Cachify
* Cachify Memcached vs. Cachify Festplatte