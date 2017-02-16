Welcome to the copona wiki!

# [[Improvements over Opencart]]
# [[Security fixes]]
# [[New Opencart (brainstorm)]]
# [[Documentation (notes)]]
# Dev Codex
* Code formatting
 * https://github.com/copona/copona/issues/58 
* IDE settings
 * TODO: migrate to PSR-1
 * we use Netbeans 8.1 IDE with auto code formatting. Please, write an email to info@copona.org for a settings

* Gitignore
 * to ignore file or folder for now, just add "-gitignore" as part of file or folder name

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

# Debugging
 * Add `define('DEBUG', true)` in config.php, or limit it for IP.
 * then use of `pr()` and `prd()` functions.

# API
 * [[admin autocomplete]]