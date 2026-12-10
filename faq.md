# Troubleshooting

<br>

### Q: The Page appears white, without any styles.  
> The static content is not being displayed. You are either using SSL and AoWoW is unable to detect it or STATIC_HOST is not defined properly. Either way this can be fixed via config `php aowow --configure`

<br>

### Q: Fatal error: Can't inherit abstract function `\<functionName> (previously declared abstract in \<className>) in \<path>`  
> You are using multiple cache optimization modules for php that are in conflict with each other. (Zend OPcache, XCache, ..) Disable all but one.

<br>

### Q: How can i get the modelviewer to work?  
> You can't anymore. Wowhead switched from Flash to WebGL (as they should) and moved or deleted the old files in the process.

<br>

### Q: I'm getting random javascript errors!  
> Some server configurations or external services (like Cloudflare) come with modules, that automatically minify js and css files. Sometimes they break in the process. Disable the module in this case.

<br>

### Q: Some search results within the profiler act rather strange. How does it work?  
> Whenever you try to view a new character, AoWoW needs to fetch it first. Since the data is structured for the needs of TrinityCore and not for easy viewing, AoWoW needs to save and restructure it locally. To this end, every char request is placed in a queue. While the queue is not empty, a single instance of `prQueue` is run in the background as not to overwhelm the characters database with requests. This also means complex search queries can't be run against the characters database and have to use the incomplete/outdated cached profiles of AoWoW.

<br>

### Q: Screenshot upload fails, because the file size is too large and/or the subdirectories are visible from the web!  
> That's a web server configuration issue. If you are using Apache you may need to [enable the use of .htaccess](http://httpd.apache.org/docs/2.4/de/mod/core.html#allowoverride). Other servers require individual configuration.

<br>

### Q: An Item, Quest or NPC i added or edited can't be searched. Why?  
> A search is only conducted against the currently used locale. You may have only edited the name field in the base table instead of adding multiple strings into the appropriate \*_locale tables. In this case searches in a non-english locale are run against an empty name field.

<br>

### Q: Images embedded in readable Items / Gameobjects are missing!  
> Check that you didn't change the case of the files extracted from the mpq archives. The paths stored in TDBs page_text table are used as \<img> src and while AoWoW is case agnostic and will happily process all files, a web server runnig on a unix system will only serve files matching the exact case.
