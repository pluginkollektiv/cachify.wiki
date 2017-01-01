Language: [en](https://github.com/pluginkollektiv/cachify/wiki/en-Changelog), [de](https://github.com/pluginkollektiv/cachify/wiki/de-Versionsverlauf)

### Version 2.2.4 vom 15.08.2016
* Cache für gemischte HTTPS und HTTP-Umgebungen behoben
* Behebt ein Problem mit der Symboldarstellung in der Admin-Toolbar
* Stellt die Kompatibilität mit der aktuellen WordPress-Version sicher

### Version 2.2.3 vom 12.07.2016

* Neu: Eine POT-Datei generiert
* Neu: formale deutsche Übersetzung (Sie) hinzugefügt
* README.md aktualisiert, übersetzt und formatiert
* Verwaiste Link-Adressen in Plugin und Sprachdateien aktualisiert
* Plugin Autor aktualisiert

### Version 2.2.2 vom 12.03.2015

* Fehlerbehebung: Parameter-Rückgabe beim Filter _dashboard_glance_items_
* Großzügige Anwendung des Filters _esc_html_

### Version 2.2.1 vom 13.12.2014

* Korrektur für den Fehler &#8220;_Call to undefined function is_plugin_active_for_network_&#8220;

### Version 2.2.0 vom 27.11.2014

* Darstellung des Buttons &#8220;Cache leeren&#8221; im Frontend der WordPress-Installation
* Steuerung der Anzeige (ein- und ausblenden) des Buttons &#8220;Cache leeren&#8221; via Filter

### Version 2.1.9 vom 29.10.2014

* Anpassung des Pfades in der Dateiausgabe von _robots.txt_: _Disallow: /wp-content/cache/cachify/_

### Version 2.1.8 vom 21.07.2014

* HHVM-Support für Memcached unter Nginx

### Version 2.1.7 vom 01.06.2014

* <del>Wegen Abmahnung gelöscht</del>
* Cache-Regenerierung beim Veröffentlichen von CPT
* Weitere Sicherheitsmaßnahmen
* Sourcecode-Refactoring

### Version 2.1.6 vom 08.04.2014

* Button &#8220;Cache leeren&#8221; sichtbar sowohl in WP 3.8 wie WP 3.9

### Version 2.1.5 vom 07.04.2014

* Unterstützung für WordPress 3.9
* Einblendung des &#8220;Cache leeren&#8221; Buttons in allen Auflösungen

### Version 2.1.4 vom 24.01.2014

* Unterstützung für WordPress 3.8.1

### Version 2.1.3 vom 31.12.2013

* <a href="#cachify-publish-status">Steuerung der Cache-Leerung bei Artikel-Updates</a>
* Plugin-Lokalisierung
* Interne Umbauten

### Version 2.1.2 vom 12.12.2013

* Optimierung für WordPress 3.8
* Optional: Cache-Leerung bei neuen Kommentaren

### Version 2.1.1 vom 16.10.2013

* Hook <a href="https://gist.github.com/sergejmueller/6990637" target="_blank">cachify_skip_cache</a> für die Steuerung der Cache-Bildung pro Seite
* Unterstützung des MP6 Plugins

### Version 2.1.0 vom 04.10.2013

* Cache-Reset beim Deaktivieren des Plugins

### Version 2.0.9 vom 16.09.2013

* Quelltext-Minimierung per Selectbox und Hook
* Interne Umstellung auf Konstanten

### Version 2.0.8 vom 21.08.2013

* <del>Wegen Abmahnung gelöscht</del>

### Version 2.0.7 vom 31.07.2013

* Support für Memcached (Nginx only)
* Kompatibilität zu WordPress 3.6
* Cache-Neuaufbau bei Theme-Wechsel
* Code-Optimierungen und Bereinigungen

### Version 2.0.6 vom 23.03.2012

* Cache-Neuaufbau für eine Blogseite bei neuem Kommentar erst dann, wenn der Kommentar freigeschaltet ist.

### Version 2.0.5 vom 23.01.2013

* Überarbeitetes Plugin-Handbuch
* Änderung an Systemvoraussetzungen
* Check für angemeldete Nutzer bei APC als Methode
* Kein Cache bei Jetpack Mobile Theme
* Cache-Leerung nach WordPress-Update

### Version 2.0.4 vom 15.08.2012

* Dashboard: Trennung der Cache-Gesamtgröße vor Diskussionswerten

### Version 2.0.3 vom 01.08.2012

* Support für Custom Post Types hinzugefügt
* Erweiterung der WP-internen _robots.txt_ um _Disallow: /wp-content/cache/_
* Hook _cachify_flush_cache_ zum Cache-Leeren

### Version 2.0.2 vom 12.6.2012

* Unterstützung für WordPress 3.4
* Hochauflösendes Plugin-Icon für Retina-Displays
* Eliminierung des Icons aus der Admin-Sidebar
* Behandlung für ältere PHP-### Versionen

### Version 2.0.1 vom 12.3.2012

* Cache-Reset beim Veröffentlichen geplanter Beiträge (_Cachify_ DB)
* Optimierung des Autoload-Prozesses
* Textliche Anpassungen

### Version 2.0 vom 5.3.2012

* Offizielle _Cachify_-Homepage: <a href="http://cachify.de/" target="_blank">cachify.de</a>
* Komplett überarbeitete Oberfläche der Einstellungen
* Inline-Hilfe direkt im Plugin (ab WordPress 3.3)
* Cache-Größe auf dem Admin-Dashboard
* HDD-Cache für noch kürzere Response-Zeiten
* Modularisierung des Quelltextes
* Keine Cache-Ausgabe für Kommentatoren
* WordPress 3.1 (3.3 empfohlen) &#038; PHP 5.1.2 als Mindestanforderung
* APC 3.0.0 (3.1.4 empfohlen) als Mindestanforderung
* Cache-Reset pro Artikel bei Kommentarstatusänderungen

### Version 1.5.1 vom 6.2.2012

* APC Proxy: _zlib.output_compression = Off_ für Apache Webserver

### Version 1.5 vom 14.01.2012

* Code-Formatierung
* Veränderung des Toolbar-Buttons &#8220;Cache leeren&#8221;
* Überarbeitung des regulären Ausdrucks für die HTML-Minimierung

### Version 1.4 vom 23.12.2011

* <a href="https://plus.google.com/+SergejMüller/posts/ctV6cjbUV87">Xmas Edition</a>

### Version 1.3 vom 20.12.2011

* Unterstützung für APC-Erweiterung
* Umsiedlung der Schaltfläche innerhalb der Admin Bar

### Version 1.2.1 vom 01.12.2011

* Icon für die Admin Bar

### Version 1.2 vom 21.11.2011

* _Cache leeren_ Schalter für die Adminbar
* Testbetrieb unter WordPress 3.3
* Verknüpfung mit <a href="http://wpseo.de/">wpSEO</a> (Cache-Leerung bei Optionsänderungen)

### Version 1.1 vom 16.08.2011

* Automatische Prüfung auf eventuelle Fehlgenerierungen
* Modifizierung der Code-Struktur
* Eliminierung der Inline-Hilfe (oben rechts)
* Verknüpfung der Online-Hilfe mit einzelnen Optionen

### Version 1.0 vom 21.06.2011

* Leerung des Cache beim Aktualisieren von statischen Seiten
* Seite mit Plugin-Einstellungen
* Inline-Dokumentation innerhalb der Optionsseite
* Ausschluss von Passwort-geschützten Seiten
* WordPress 3.2 Support
* Unterstützung der WordPress Multisite Blogs
* Umstellung auf den template_redirect-Hook (Plugin-Kompatibilität)
* Interne Code-Bereinigung

### Version 0.9.2 vom 17.05.2011

* HTML-Minimierung durch Entfernung unnötiger Leerräume
* Flattr-Link

### Version 0.9.1 vom 27.01.2011

* Cache-Reset bei geplanten Beiträgen
* Unterstützung für das Carrington-Mobile Theme

### Version 0.9 vom 14.01.2011

* Workaround für Redirects

### Version 0.8 vom 11.01.2011

* Blacklist für PostIDs
* Blacklist für UserAgents
* Ausnahme für WP Touch
* Ausgabe des Zeitpunktes der Generierung
* Umbenennung der Konstanten

### Version 0.7 vom 10.01.2011

* Davor, danach: Ausgabe des Speicherverbrauchs

### Version 0.6 vom 09.01.2011

* Live auf wordpress.org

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