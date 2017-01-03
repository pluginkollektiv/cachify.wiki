Language: [[en|en Cache Method]], [[de|de Caching Methoden]]

# not finished!!!

_Cachify_ can manage the web page cache using 4 different cache techniques: database, APC, memcached (Nginx only) and hard disk. In the following, necessary adjustments to server system files are described in detail.

### Database
No system file extension required.

### robots.txt adjustion
To ensure that Google and other search engines don't index the static contents of the cache folder (otherwise duplicate content), the _robots.txt_ file in the main directory of a WordPress installation should be expanded by disallow the path to the cache file. A _robots.txt_ could be like this:

```
User-agent: *
Disallow: /wp-content/cache/cachify/
Allow: /
```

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

### Additional links with analyzes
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

# Jumping marks
* [[Features|en Features]]
* [[Functionality|en Functionality]]
* [[Settings|en Settings]]
* [[Cache Method|en Cache Method]]
* [[Donate|en Donate]]
* [[Download|en Download]]
* [[FAQ|en FAQ]]
* [[Changelog|en Changelog]]