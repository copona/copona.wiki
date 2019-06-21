* Denotation wiki, documentation 

Command line (and others) arguments [StackOverflow](https://stackoverflow.com/a/36787811/1720476):
~~~
    square brackets [optional option]
    angle brackets <required argument>
    curly braces {default values}
    parenthesis (miscellaneous info)  
~~~


* Debugging
  * use `pr()`, `prd()` and `ddd()` functions
* Testing
 * Project to consider: https://github.com/beyondit/opencart-test-suite 
* Code formatting
 * PSR-2 modifications:
   * array key => value pair align
   * space around concatenation (.) like ```"Cop" . "ona"```
 * https://github.com/copona/copona/issues/58 
* Variable Naming
 * Language string prefixes:

`text_...` - means, some TEXT, the user will see. Key should be as unique as possible. In the future - reducing domains for core COpona to a single one.

`label_...` - means, some LABEL, either for Input or Table Headings, etc.

`help_...` - means, mostly for Admin but can be used also for Frontend - some "tooltip", or "help icon" - additional instructions.

`placeholder_...` - specifically, text, which will appear as a placeholder. Keep in mind - this text IS NOT visible, if the field has been filled in. So please, use additional `help_...` tooltips wherever it's needed.

* IDE settings
 * TODO: migrate to PSR-1
 * we use Netbeans 8.1 IDE with auto code formatting. Please, write an email to info@copona.org for a settings

* Gitignore
 * to ignore file or folder for now, just add "-gitignore" as part of file or folder name


# Coding Style recomendations

* A class should have less than nine functions.
* A class should have less than nine variables.
* A function line length should be less than five lines.(Except brackets) 
* A function shouldn't take argument more than three. (one: good, two: normal, three: think to encapsulate arguments. 
* A function shouldn't return result more than one type.
* Do not use Short tags! Except, short tag for echo (as it is available always from php 5.4). Use like this:
~~~php
<?= $text_string ?>
~~~

## WIP: phpfmt configuration for Microsoft Visual Code

~~~
"phpfmt.enable_auto_align" : true, // Auto align

~~~


* Write meaningful comments. Mostly - not _how_  it works, but _why_ it works.
