Language: [en](https://github.com/pluginkollektiv/cachify/wiki/en-Functionality), [de](https://github.com/pluginkollektiv/cachify/wiki/de-Funktionsweise)

Zwar bietet _Cachify_ nicht den Funktionsumfang einiger Monster-Plugins der Branche, das Caching-Plugin erfüllt jedoch den Zweck vollkommen und äußerst zuverlässig. Und das mit sehr minimalen Mitteln und überschaubarem Code. Dadurch bleibt es übersichtlich und schnell.

Was macht also _Cachify_? Ruft ein Besucher eine Blogseite auf, prüft das Cache-Plugin, ob diese Seite bereits im Cache als statischer Quelltext vorliegt. Im Positivfall kommt die zwischengespeicherte Version der Seite zur Ausgabe. Andernfalls befördert die smarte Cache-Lösung den aktuellen Seiteninhalt in den Zwischenspeicher, welcher sich je nach Einstellung in der WordPress-Datenbank, der Server-Festplatte oder im Server-Speicher via APC-Modul befindet. Beim nächsten Aufruf der Seite im Browser würde diese also aus dem Cache eingelesen und direkt an den Browser gesendet.

Der Vorteil der Technik wird schnell klar: Inhalte liegen in statischer Form zur Ausgabe vor und werden nicht erst durch unzählige Datenbankzugriffe und dynamische PHP-Scripte in die Ausgangsform zusammengeführt.

Zusätzlich profitiert auch die Ladezeit der Blogseiten, weil Webseiten prompter vom Server ausgeliefert werden. Im Testlabor konnte _Cachify_ eine Reduzierung der Datenbankabfragen um 80 Prozent und die Ausführungszeit um bis zu 60 Prozent senken. Summa Summarum: Die Datenbank und der Server werden spürbar entlastet.

![Cachify-Ausgabe im Quelltext](https://github.com/pluginkollektiv/assets/blob/master/cachify/images/cachify-cache-vergleich.png)
_Cachify im Einsatz: Plugin-Ausgabe im Quelltext_

**Cache-Reset: Automatisch und manuell**

Nach neu angelegten oder modifizierten Beiträgen leert _Cachify_ den kompletten Cache, da nach der Veröffentlichung des Artikels zu viele Veränderungen bzw. Verschiebungen innerhalb der Archivseiten zu erwarten sind. Ein effizienteres Management würde die Komplexität der Cache-Lösung steigern. Ausnahme: Änderungen an Kommentaren bewirken einen Neuaufbau des Cache ausschließlich für die betroffene Blogseite.

Ebenfalls zugunsten der Übersichtlichkeit und der Einfachheit des Codes stossen selten ausgeführte Element-Aktionen wie beispielsweise neu angelegte Kategorien und Tags keinen Cache-Refresh an. Bei Bedarf die _Cachify_-Schaltfläche _Cache leeren_ (Papierkorb-Icon) in der Admin Bar betätigen &#8211; daraufhin wird der aufbewahrte Zwischenspeicher eliminiert, mit der Neuindexierung der Daten wird begonnen. Netzwerkweit aktiviertes Plugin leert in diesem Fall den Cache aller Multisite-Blogs.

Die Einblendung der Schaltfläche &#8220;Cache leeren&#8221; kann über den Plugin-eigenen Filter _cachify_user_can_flush_cache_ gesteuert werden. Im Lieferzustand bekommen alle WordPress-Nutzer mit der Rolle _Administrator_ den Button angezeigt und können diesen für die Leerung des Cache-Bestandes nutzen.

![Cachify Adminbar Icon](https://github.com/pluginkollektiv/assets/blob/master/cachify/images/cachify-toolbar-icon.png)
_Cachify-Cache leeren bequem in der WordPress Adminbar_

**Automatische Leerung des Cache-Vorrats**

* Nach Veröffentlichung neuer Beiträge
* Nach Veröffentlichung neuer Seiten
* Nach Veröffentlichung neuer Custom Post Types
* Nach Veröffentlichung geplanter Beiträge (nur _Cachify_ DB)
* Nach WordPress-Aktualisierung
* Beim Klick auf den Papierkorb-Button in der Adminleiste
* Beim Speichern von _Cachify_&#8211; und <a href="https://plus.google.com/b/106964298865639944324/" target="_blank">wpSEO</a>-Optionen

**&#8211; Interne Ausnahmeliste** (Bereiche, die vom Cache ausgenommen sind)

* Passwort-geschützte Seiten
* Feeds
* Trackbacks
* Robots
* Vorschau
* Mobile-Themes (WP-Touch, Carrington, Jetpack Mobile)
* Suche
* Fehlerseiten

**Schlusswort**

Die Dimension der Blogs mit eingesetztem Caching-Plugin ist sekundär: Das Ziel ist immer, die Datenbankanfragen und PHP-Ausführungen zu reduzieren, um den Server zu entlasten und die Anzeige-Geschwindigkeit zu beflügeln. Als Faustregel gilt: Je weniger Dynamik und Flexibilität, desto kluger der Cache, desto geschwinder die Webseiten.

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