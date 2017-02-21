## Products add/edit
* Admin Images manager search
 * Implement partial files/folders patter search
  * case insensitive
  * multibyte characters windows/*ix
     * If MB is the goal, we need to alter database from UTF8 charset to UTF8MB4 charset. Text uses more storage, but storage is cheap :) (LK)
* Inline Javascript move to external source
    * External assets are nice, but pose privacy risks that might need to be discussed. (LK)