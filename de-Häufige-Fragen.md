Language: [en](https://github.com/pluginkollektiv/cachify/wiki/en-FAQ), [de](https://github.com/pluginkollektiv/cachify/wiki/de-H%C3%A4ufige-Fragen)

Hat das Online-Handbuch nicht alle Fragen beantwortet? Vielleicht helfen die nachfolgenden Antworten auf die häufig gestellten Fragen.

***

### PHP Fatal error: Cannot use output buffering in output buffering display handlers in Unknown on line 0
Nach der Inbetriebnahme des Caching-Plugins kann es zu abgebildeter Fehlermeldung kommen. Der Hinweis erscheint, weil keine Cache-Festplattendateien zur Ausgabe existieren. Das liegt vermutlich daran, dass _Cachify_ keine Files im Cache-Ordner ablegen konnte. Bitte Schreibrechte für den Cache-Ordner (zu finden im WordPress-Verzeichnis _wp-content_) prüfen und ggf. korrekt setzen.

***

### Meine Website sieht nach der Aktivierung von Cachify in einigen Teilen kaputt aus! ###
Bitte stellen Sie sicher, dass es kein Problem durch die Cache-Minimierungsfunktion gibt. Deaktivieren Sie es oder verwenden Sie nur HTML. Falls das Problem weiterhin besteht, können Sie es in den [Support-Foren] (https://wordpress.org/support/plugin/cachify) melden. Mit dieser Funktion werden alle unnötigen Zeichen wie Umbrüche und HTML-Kommentare aus dem Quellcode entfernt.

***

### Cachify HDD: Zeichenkodierung funktioniert nicht korrekt
Durch die Umstellung auf _Cachify_ HDD wird kein PHP ausgeführt. Bei falsch konfigurierten Servern kann dadurch zur fehlerhaften Darstellung der Sonderzeichen auf Webseiten kommen. Der Fehler lässt sich durch eine Erweiterung der Systemdatei .htaccess beheben: _AddDefaultCharset UTF-8_

***

### CDN-Unterstützung in Cachify?
Aktuell verfügt das Caching-Plugin für WordPress über keine Anbindung an einen CDN-Anbieter. Zwar wird das Buzzword [CDN](http://de.wikipedia.org/wiki/Content_Delivery_Network) (Content Delivery Network) als Performance-Faktor angepriesen, für WordPress-Websites mit nationalem Publikum macht CDN wenig Sinn. Siehe den Beitrag „[Macht kein CDN](https://plus.google.com/114450218898660299759/posts/NgZn7yHsQo7)“.

***

### PHP OPcache als Caching-Methode?
Im Vergleich zu APC ([Alternative PHP Cache](http://de.wikipedia.org/wiki/Alternative_PHP_Cache)) ist [PHP OPcache](http://php.net/manual/de/book.opcache.php) nicht in der Lage, Inhalte mit benutzerdefinierten Schlüsseln (_Keys_) und Werten (_Values_) aufzunehmen. Aus diesem Grund kann _Cachify_ den _PHP OPcache_ als Caching-Methode nicht berücksichtigen.

***

### Wann leert Cachify automatisch seinen Cache? ###
* Nach Veröffentlichung neuer Beiträge
* Nach Veröffentlichung neuer Seiten
* Nach Veröffentlichung neuer Custom Post Types
* Nach Veröffentlichung geplanter Beiträge (nur _Cachify_ DB)
* Nach WordPress-Aktualisierung
* Beim Klick auf den Papierkorb-Button in der Adminleiste
* Beim Speichern von _Cachify_&#8211; und <a href="https://plus.google.com/b/106964298865639944324/" target="_blank">wpSEO</a>-Optionen

***

### Welche Bereiche der Website werden nicht standardmäßig gecached? ###
* Passwort-geschützte Seiten
* Feeds
* Trackbacks
* Robots
* Vorschau
* Mobile-Themes (WP-Touch, Carrington, Jetpack Mobile)
* Suche
* Fehlerseiten

***

### Der Cache-Ordner wird von Suchmaschinen indexiert! ###
Um sicherzustellen, dass Google und andere Suchmaschinen den statischen Inhalt des Cache-Ordners nicht indexieren (sonst könnte es doppelte Inhalte geben), sollte die im Hauptverzeichnis einer WordPress-Installation befindliche Datei robots.txt erweitert werden, indem der Pfad zum Ordner mit Cache-Dateien gesperrt (disallow) wird. Dieses Problem sollte nur auftreten, wenn eine *statische robots.txt* verwenden wird oder der *wp-content*-Pfad geändert wurde. Und so könnte eine robots.txt aussehen:

```
User-agent: *
Disallow: /wp-content/cache/cachify/
Allow: /
```

***

# Sprungmarken
* [Funktionen](https://github.com/pluginkollektiv/cachify/wiki/de-Funktionen)
* [Funktionsweise](https://github.com/pluginkollektiv/cachify/wiki/de-Funktionsweise)
* [Einstellungen](https://github.com/pluginkollektiv/cachify/wiki/de-Einstellungen)
* [Caching-Methoden](https://github.com/pluginkollektiv/cachify/wiki/de-Caching-Methoden)
* [Unterstützung](https://github.com/pluginkollektiv/cachify/wiki/de-Unterst%C3%BCtzung)
* [Download](https://github.com/pluginkollektiv/cachify/wiki/de-Download)
* [Häufige Fragen](https://github.com/pluginkollektiv/cachify/wiki/de-H%C3%A4ufige-Fragen)
* [Versionsverlauf](https://github.com/pluginkollektiv/cachify/wiki/de-Versionsverlauf)