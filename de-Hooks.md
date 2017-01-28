Language: [[en|en Hooks]], [[de|de Hooks]]

Hooks erlauben es dem Nutzer, den Funktionsumfang eines WordPress-Plugins zu erweitern. Nachfolgende Hooks sind in *Cachify* hinterlegt und lassen sich via Code ansprechen bzw. steuern:

### cachify_skip_cache
Erweiterung der Ausnahmeliste.

Code Beispiele:
```
// Cache-Ausnahme für die Kategorie Example
add_filter(
    'cachify_skip_cache',
    function() {
    	return (
    	    in_category('example') ? true : false
    	);
    }
);
```

```
// Cache-Ausnahme für die Startseite
add_filter(
    'cachify_skip_cache',
    function() {
    	return is_home();
    }
);
```

*Typ: Boolean*

### cachify_minify_ignore_tags
Steuerung der Minimierung der Browser-Ausgabe.

*Typ: Array*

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