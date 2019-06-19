Welcome to the copona wiki!

# [[Latest migration notes to Copona commits]]
# [[Improvements over Opencart]]
# [[Security fixes]]
# [[New Opencart (brainstorm)]]
# [[Documentation (notes)]]
# [[Dev Codex]]
# [[Hooks system]]
# [[Extension]]

# [[SQL changes during development (dirty hack)]]

# Roadtour, Plans, TODO
* Documentation
* [[Migration from Opencart]]
* [[Improved installation]]
* [[Plugins engine]]
* [[SEO improvements]]
* Language administration, strings output
 * Implement translations as `_()` and `__()` functions
* [[Admin improvements]]
* [[Performance improvements]]
 * [[Products "count" for categories in frontend]]
 * [[Cache engine improvements]]
* Security
 * [[.htaccess file]]
 * [[Session timeout, settings, gc_maxlifetime]]
* [[Theme directory functions]]
* [[Content meta]]
# Debugging
 * Add debug config values:
~~~
DEBUG_SQL=false <<-- logs for MySQL selects in storage/private/logs/ directory.
DEBUG_MODE=false <<-- true - will set Whoops and debug functions output
DEBUG_ALLOW_IP=[1.2.3.4,2001:cdba:0000:0000:0000:0000:3257:9652] <<-- override DEBUG_MODE for `pr()` and `prd()`
~~~
 * then use of `pr()` and `prd()` functions.
 * watch for webserver logs and `storage/private/logs/`

# API
 * [[admin autocomplete]]