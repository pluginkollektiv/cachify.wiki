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