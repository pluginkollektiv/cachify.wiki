Language: [en](https://github.com/pluginkollektiv/cachify/wiki/en-Settings), [de](https://github.com/pluginkollektiv/cachify/wiki/de-Einstellungen)

Einstellungsmöglichkeiten sind auf der Plugin-Optionsseite nach Wünschen und Gegebenheiten frei veränderbar. Nach dem Speichern der Optionen leert sich der Website-Cache und vorgenommene Einstellungen beginnen mit ihrer Wirkung. Nachfolgend werden einzelne Plugin-Optionen erklärt.

***

### Cache-Aufbewahrungsort

Es sind 4 Methoden für die Zwischenspeicherung der Inhalte verfügbar. Zu beachten ist, dass bei _APC_, _Memcached_ und _Festplatte_ diverse Anpassungen an Server-Konfigurationsdateien notwendig sind (siehe [hier](https://github.com/pluginkollektiv/cachify/wiki/de-Caching-Methoden)).

* _Datenbank_ steht immer zur Verfügung.
* _APC_ nur bei installiertem <a href="http://de.wikipedia.org/wiki/Alternative_PHP_Cache" target="_blank">Alternative PHP Cache</a> ab Version 3.1.4.
* _Memcached_ bei aktivem <a href="http://php.net/manual/en/book.memcached.php" target="_blank">Memcached</a> aufgesetzt auf Nginx.
* _Festplatte_ als Caching-Art kann ausschließlich bei aktivierten [WordPress-Permalinks](https://codex.wordpress.org/Using_Permalinks) genutzt werden.

***

### Cache-Gültigkeit

Aufbewahrungsdauer der Inhalte im Cache in Stunden. Funktionsweise: Erreicht die Lebensdauer einer Webseite im Cache den festgelegten Zeitraum, wird dieser Eintrag aus dem Cache entfernt und durch aktuelleren Inhalt ersetzt. Bei CMS-Seiten lohnt sich eine Zahl im Monatsbereich. Eine _0_ (Null) bedeutet einen unbefristet gültigen Cache. Bei _Festplatte_ als Caching-Art kann diese Option aus technischen Gründen nicht berücksichtigt werden.

***

### Cache-Generierung: Kein Cache-Aufbau durch angemeldete Benutzer

In aktivierter Form sorgt die Checkbox dafür, dass alle Blogleser _ausgenommen eingeloggte und bereits kommentierende Nutzer_ den Cache initialisieren dürfen und die zwischengespeicherte Version einer Blogseite angezeigt bekommen. Praktisch, wenn angemeldete Blog-Autoren und Administratoren beispielsweise die integrierte Admin-Bar oder Editieren-Links im Theme eingeblendet bekommen, die gewiss nicht zum Bestandteil der zwischengespeicherten Cache-Seite werden sollen.

Nicht aktivierte Option bedeutet, angemeldete und kommentierende Nutzer sehen identische Ausgabe der Webseiten wie gewöhnliche Besucher (es wird also nicht unterscheiden und alle sehen alles gleich). Andernfalls dürfen angemeldete und kommentierende Nutzer keine Cache-Variante der Seite erzeugen bzw. ausgeliefert bekommen.

Bei _APC_, _Memcached_ und _Festplatte_ als Caching-Methode muss zusätzlich zur Option eine Anpassung der Server-Systemdatei (_.htaccess_ etc.) vorgenommen werden, siehe dazu [hier](https://github.com/pluginkollektiv/cachify/wiki/de-Caching-Methoden).

***

### Cache-Generierung: Cache bei neuen Kommentaren leeren

Die aktivierte Option setzt den kompletten Cache-Bestand bei neuen Kommentaren zurück. Kann nützlich sein, um die dynamische Ausgabe der Kommentaranzahl pro Beitrag auf Blogseiten wie die Startseite, Archivseiten, etc. aktuell zu halten.

Diese Funktion wird ausschließlich auf kleineren Projekten empfohlen, wo selten kommentiert wird, da der Cachify-Cache andernfalls zu oft neu aufgebaut werden müsste.

***

### Cache-Ausnahmen: Post/Page-IDs

Erweiterung der Ausnahmeliste für einzelne Blogseiten. Eine Komma-separierte Liste an Post- und/oder Page-IDs, die vom Cache ausgeschlossen werden sollen.

_Beispiel: 1, 2, 3_

Integrierter Filter: <a href="https://gist.github.com/sergejmueller/6990637" target="_blank">cachify_skip_cache</a>

***

### Cache-Ausnahmen: Browser User-Agents

Erweiterung der Ausnahmeliste für einzelne Browser. Komma-separierte Liste der <a href="http://de.wikipedia.org/wiki/User_Agent">User Agents</a> (gerne nur der wesentliche Teil des Strings), die vom Cache ausgeschlossen werden sollen.

_Beispiel: MSIE 6, Opera_

***

### Cache-Minimierung

Minimierung (<a href="http://en.wikipedia.org/wiki/Minification_(programming)">Minification</a>) der Browser-Ausgabe. Überflüssige Zeichen wie Umbrüche und HTML-Kommentare werden aus dem Quelltext entfernt. Geht die Darstellung der Blogseite stellenweise kaputt, (z.B. Adsense-Werbebanner sind verschwunden), gehört die Option entweder gänzlich deaktiviert oder nur auf HTML beschränkt.

Integrierter Filter: _cachify_minify_ignore_tags_

---

# Sprungmarken
* [Funktionen](https://github.com/pluginkollektiv/cachify/wiki/de-Funktionen)
* [Funktionsweise](https://github.com/pluginkollektiv/cachify/wiki/de-Funktionsweise)
* [Einstellungen](https://github.com/pluginkollektiv/cachify/wiki/de-Einstellungen)
* [Caching-Methoden](https://github.com/pluginkollektiv/cachify/wiki/de-Caching-Methoden)
* [Unterstützung](https://github.com/pluginkollektiv/cachify/wiki/de-Unterst%C3%BCtzung)
* [Download](https://github.com/pluginkollektiv/cachify/wiki/de-Download)
* [Häufige Fragen](https://github.com/pluginkollektiv/cachify/wiki/de-H%C3%A4ufige-Fragen)
* [Versionsverlauf](https://github.com/pluginkollektiv/cachify/wiki/de-Versionsverlauf)