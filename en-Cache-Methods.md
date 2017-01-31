Language: [[en|en Cache Methods]], [[de|de Caching Methoden]]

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
If APC (3.1.4 or greater) is installed as PHP extension on the server, a corresponding option is available within the plugin settings. After activation, _Cachify_ stores the generated HTML of the called blog pages in the cache of the PHP extension (shared memory) and requires no database queries or dynamic PHP commands when requesting the blog pages. The response and return time of the server is above average when retrieving the blog pages from the APC cache.

To access the APC buffer _Cachify_ provides a mediation file - under _plugins/cachify/apc/proxy.php_. This so-called proxy file analyzes the cache supply for the existence of the currently called web page, reads the content in the case of success and sends it directly to the browser.

_Cachify_ stores the output files in GZIP compressed form so that no processes are required for additional GZIP compression and DEFLATE operations on the web server. The caching plugin takes the compression and the correct output to the server. Processor and memory-saving.

The integration of the proxy file differs according to the web server. Basically it is a _auto_prepend_file_ call for PHP files which depending on the host and the given privileges is integrated in _.htaccess_ or _php.ini_.

_.htaccess_ example (Apache):

```
<Files index.php>
    php_value auto_prepend_file /absolute path to/plugins/cachify/apc/proxy.php
</Files>
```

Example for _nginx_ instances:

```
location ~ .php {
    include fastcgi_params;
    fastcgi_pass 127.0.0.1:9000;
    fastcgi_param PHP_VALUE auto_prepend_file=/absolute path to/plugins/cachify/apc/proxy.php;

    location ~ /wp-admin/ {
        include fastcgi_params;
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_param PHP_VALUE auto_prepend_file=;
    }
}
```

The file integration of this kind bypasses the time-consuming execution of the not quite "light" WordPress cores and saves all database accesses. Positive side effect: The WordPress source code remains unchanged and remains upgradeable.

***

### Memcached (Nginx only)
_Cachify_ provides another caching method in conjunction with the Web server: Memcached. After selecting the plugin option (if available) and the customization of the Nginx configuration file, the technology shines with its outstanding speed because the cache is stored in the RAM of the server by the plugin and delivered directly to the browser by the web server (Nginx).

A cache delivery cann't be faster and more straightforward. Perfect teamwork between web server and memcached.

Extension of the Nginx configuration file (https://gist.github.com/sergejmueller/6113816#file-gistfile1-txt)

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

_Notes about Nginx customizations_

* For domains with [FQDN](http://en.wikipedia.org/wiki/Fully_qualified_domain_name), the variable ${http_host} must be used instead of ${host}.
* If you have errors please try to change `memcached_pass localhost:11211;` to `memcached_pass 127.0.0.1:11211;`. This forces IPv4 because some servers that allow ipv4 and ipv6 are configured to bind memcached to ipv4 only.

#### Why only for Nginx?

* Apache does not provide a direct link to Memcached - in order to access and output caching data a detour via a PHP file would have to be done (analog to _Cachify_ APC). Deficit: The PHP interpreter is started and demands time-intensive execution time.
* The execution time also slows down in addition because the read-out memcached data would have to be compressed in GZIP from the PHP script if the compression on the server level is turned off.
* Memcache**d** (not Memcache) is installed on barely an Apache web server. Even large hosters do not offer the module because reliable and user-separated memory management can not be ensured.

After numerous tests and analyzes it is clear that the storage of the web pages in Memcache in connection with an Apache web server doesn't lead to an expected performance gain - _Cachify HDD_ as a caching type is much more efficient in this case.

It looks quite different on web servers with Nginx: Nginx is able to access the memcached inventory and deliver it in compressed form. Without intermediate steps and in expected performance. The Nginx module [HttpMemcachedModule](http://wiki.nginx.org/HttpMemcachedModule) is always a part of a web server installation (Nginx).

#### Why not memcache?
The binary implementation of memcache is extremely poor so data can not be stored reliably.

***

### Hard disk (HDD Cache)
If the _hard disk_ is selected as the location for the cache _Cachify_ stores the generated HTML code of the requested blog pages on the HDD of the web server - one HTML file per web page.
The server will make the redirections to the appropriate cache file. The startup of the PHP interpreter is completely eliminated und this provides an additional boost of performance.

Before the option is selected in the Cachify settings, a new folder called _cache_ with 777 as rights should be created in the WordPress directory wp-content (later also more restrictive if the functionality of the plugin is not affected). If this path already exists the permissions are only to check. The plugin will try to create the folder itself, but in the event of an error the script would end with a hint. For this reason prefer to prevent this.

The Apache or Nginx web server controls the negotiation between the page call the browser made and the existing cache file. Correspondingly, this task is delegated to the server. This can be done by extending the Apache file _.htaccess_ or the [Nginx configuration file](http://playground.ebiene.de/nginx-wordpress-optimieren/). Examples of implementations follow below.

In addition to a HTML version of the web pages, _Cachify_ creates a GZIP compressed version. The server accesses the compressed file and will not make its own time-consuming compression of the content. This saves CPU load because files are already compressed (before).

**A description for only https and sites that are accessible via https and http follows below.**

Extension of the _.htaccess_ (Apache), if the website is **only accessible via http**: (https://gist.github.com/sergejmueller/2027249#file-htaccess)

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
        RewriteCond %{DOCUMENT_ROOT}/path to/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html.gz -f
        RewriteRule ^(.*) /path to/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html.gz [L]

        AddType text/html .gz
        AddEncoding gzip .gz
    </IfModule>

    # HTML FILE
    RewriteCond %{REQUEST_URI} /$
    RewriteCond %{REQUEST_URI} !^/(wp-admin|wp-content/cache)/.*
    RewriteCond %{REQUEST_METHOD} !=POST
    RewriteCond %{QUERY_STRING} =""
    RewriteCond %{HTTP_COOKIE} !(wp-postpass|wordpress_logged_in|comment_author)_
    RewriteCond %{DOCUMENT_ROOT}/path to/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html -f
    RewriteRule ^(.*) /path to/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html [L]
</IfModule>
# END CACHIFY
```

_.htaccess_ extension for websites that can be reached under both **http and https**: (https://gist.github.com/mcguffin/31f80070d631d56da23cefb4ef1b6649)

_Notes about .htaccess customizations_

* Within the _.htaccess_, the above extension has a higher priority and must be placed above the WordPress Rewrite rules (marked mostly by _# BEGIN WordPress … # END WordPress_).
* If the website is **only accessible via SSL/TLS**, you have to edit `/wp-content/cache/cachify/%{HTTP_HOST}%{REQUEST_URI}index.html` to /wp-content/cache/cachify/**https-**%{HTTP_HOST}%{REQUEST_URI}index.html
* Some (few) hosters (like domainFACTORY and 1und1) do not provide the Apache variable _%{DOCUMENT_ROOT}_. This results in an incomplete file path. In such cases, please manually prepend the document path (instead of a variable), see instructions [DOCUMENT_ROOT in .htaccess with server path replace](http://domainhostinfo.de/so-funktioniert-cachify-auch-bei-domainfactory/).
* Changes to the _.htaccess_ file can not be made if PHP is run as _fcgi_.
* If there are partial errors in the redirects within the blog, the [shutdown](https://gist.github.com/sergejmueller/5398965) of the _Apache Content Cache_ can help.
* If the WPTouch plugin (or another mobile plugin) is installed in WordPress, RewriteRules must be extended, see [Gist](https://gist.github.com/sergejmueller/a15b7377fde8453893f3).

_Nginx configuration file extension_ (https://gist.github.com/sergejmueller/1939164#file-gistfile1-nginxconf)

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

_Notes about Nginx customizations_

* For domains with [FQDN](http://en.wikipedia.org/wiki/Fully_qualified_domain_name), the variable ${http_host} must be used instead of ${host}.

#### General information about Cachify HDD

* The HDD caching in _Cachify_ can only be selected and used with activated WordPress permalinks. A slash at the end of the permalink is also needed. For permalinks without slash at the end, the use of a [special](https://gist.github.com/sergejmueller/5398472) .htaccess snippets is required. The snippet code replaces the provided .htaccess entry above.
* If the blog is located in a subdirectory and the associated _.htaccess_ is outside the blog directory, the path to the cache folder needs to be adjusted. [Examples as Gist] (https://gist.github.com/1949056).
* Due to technical reasons, this caching method can not automatically respect the plugin setting _No cache generation by logged in users_. If you want to display the cached version of the blog pages to _logged in and commenting users_ in WordPress, the two lines with the cookie query (_RewriteCond %{HTTP_COOKIE}_) must be excluded (# in front of it) in the code above. The option _No cache generation by logged in users_ must remain activated.
* The adjusted cache expiration can not be considered. If the cache stock has to be emptied at certain time intervals, then it is recommended to call a prepared [PHP file] (https://gist.github.com/sergejmueller/5412991) by a cronjob.
* Due to the fact that _Cachify HDD_ does not use PHP and the WordPress execution is bypassed, no sheduled WordPress posts can be executed with this method. A useful alternative would be to hit the WordPress file _wp-cron.php_ (to be located in the main directory of the WordPress instance) by using a server cronjob (ask host) or a service provider like _cronjob.de_.

***

## Control of cache empties for article updates

The necessary cache drain can be manually controlled when updating articles. Authors can decide whether the entire Cachify cache or only the cache for the affected page should be removed after the article change has been saved - practically if the change made modifications only for one page and has no (optical) effect on the orher pages.

![Cachify Publish-Status](https://github.com/pluginkollektiv/assets/blob/master/cachify/images/cachify-publish-status-en.png)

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
* [[Cache Methods|en Cache Methods]]
* [[Functionality|en Functionality]]
* [[Settings|en Settings]]
* [[Hooks|en Hooks]]
* [[FAQ|en FAQ]]
* [[Features|en Features]]
* [[Download|en Download]]
* [[Donate|en Donate]]
* [[Changelog|en Changelog]]