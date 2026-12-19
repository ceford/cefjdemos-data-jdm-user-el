<!--
{
    "source": "https://docs.joomla.org/J4.x:Optional_Technical_Requirements",
    "title": "\u03a0\u03c1\u03bf\u03b1\u03b9\u03c1\u03b5\u03c4\u03b9\u03ba\u03ad\u03c2 \u03c4\u03b5\u03c7\u03bd\u03b9\u03ba\u03ad\u03c2 \u03b1\u03c0\u03b1\u03b9\u03c4\u03ae\u03c3\u03b5\u03b9\u03c2",
    "description": " ",
    "author": ""
}
-->

Αυτή η σελίδα παραθέτει *προαιρετικές* τεχνικές απαιτήσεις, οι οποίες δεν είναι απαραίτητες
για την εγκατάσταση και την εκτέλεση του Joomla!, αλλά απαιτούνται για ορισμένα εσωτερικά API. Η λίστα
δημιουργήθηκε για το Joomla 4.

| Στοιχείο                  | Περιγραφή                                                                                                                                       |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| **Εφαρμογή**              |                                                                                                                                                 |
| JApplicationDaemon        | Απαιτεί τα `ext/pcntl` και `ext/posix` της PHP                                                                                                  |
| **Αρχεία**                |                                                                                                                                                 |
| BZ2                       | Απαιτεί το `ext/bz2` της PHP                                                                                                                    |
| GZip                      | Απαιτεί το `ext/zlib` της PHP                                                                                                                   |
| Zip                       | Απαιτεί το `ext/zip` ή το `ext/zlib` της PHP                                                                                                    |
| **Μνήμη cache**           |                                                                                                                                                 |
| APC                       | Απαιτεί το `ext/apc` της PHP στις PHP 5.3 ή 5.4, το `ext/apcu` στις PHP 5.5 ή 5.6, δεν υποστηρίζεται στην PHP 7.x (Σημείωση: ΑΥΤΟ ΠΡΕΠΕΙ ΝΑ ΕΛΕΓΧΘΕΙ) |
| APCu                      | Απαιτεί το ext/apcu της PHP στην PHP 5.3+                                                                                                       |
| CacheLite                 | Απαιτεί το πακέτο PEAR Cache_Lite (έχει δοκιμαστεί στην έκδοση 1.7.16 και λειτουργεί με την 1.8)                                               |
| Memcache                  | Απαιτεί το `ext/memcache` της PHP και έναν διακομιστή Memcache (Σημείωση: Η επέκταση Memcache δεν είναι συμβατή με την PHP 7.x)                |
| Memcached                 | Απαιτεί το `ext/memcached` της PHP και έναν διακομιστή Memcached                                                                                 |
| Redis                     | Απαιτεί το `ext/redis` της PHP και έναν διακομιστή Redis                                                                                         |
| Wincache                  | Απαιτεί το `ext/wincache` της PHP (μόνο για Windows)                                                                                            |
| XCache                    | Απαιτεί το `ext/xcache` της PHP                                                                                                                  |
| **Προσαρμογείς πελάτη**   |                                                                                                                                                 |
| LDAP                      | Απαιτεί το `ext/ldap` της PHP                                                                                                                   |
| HTTP/Curl                 | Απαιτεί το `ext/curl` της PHP                                                                                                                   |
| HTTP/Socket               | Απαιτεί να είναι ενεργοποιημένη η συνάρτηση `fsockopen()` της PHP                                                                             |
| HTTP/Stream               | Απαιτεί τη συνάρτηση `fopen()` της PHP και ενεργοποιημένη την επιλογή `allow_url_fopen`                                                        |
| **Κρυπτογραφία**          |                                                                                                                                                 |
| JCrypt                    | Απαιτεί το `ext/mcrypt` της PHP για όλους τους κρυπταλγόριθμους, εκτός από το SodiumCipher, το οποίο απαιτεί το `ext/sodium`                 |
| JKeychain                 | Απαιτεί το `ext/openssl` της PHP                                                                                                                |
| **Βάση δεδομένων**        |                                                                                                                                                 |
| Microsoft SQL Azure       | Απαιτεί το `ext/sqlsrv` της PHP (η επέκταση για PHP 5.x υποστηρίζει μόνο Windows, ενώ μια συμβατή με Linux έκδοση της επέκτασης είναι διαθέσιμη για την PHP 7.x) |
| Microsoft SQL Server      | Απαιτεί την PHP `ext/sqlsrv` (η επέκταση PHP 5.x υποστηρίζει μόνο Windows, ενώ μια συμβατή με Linux έκδοση της επέκτασης είναι διαθέσιμη για PHP 7.x) |
| MySQL                     | Απαιτεί την PHP `ext/mysql` (δεν υποστηρίζεται σε PHP 7.x)                                                                                             |
| MySQLi                    | Απαιτεί την PHP `ext/mysqli`                                                                                                                     |
| Oracle                    | Απαιτεί την PHP `ext/pdo` με υποστήριξη Oracle (διαθέσιμο μόνο για 3PD· το CMS δεν θα εκτελεστεί με αυτήν)                                                |
| PDO MySQL                 | Απαιτεί την PHP `ext/pdo` με υποστήριξη MySQL                                                                                                     |
| PostgreSQL                | Απαιτεί την PHP `ext/pgsql`                                                                                                                      |
| SQLite                    | Απαιτεί την PHP `ext/pdo` με υποστήριξη SQLite (διαθέσιμο μόνο για 3PD· το CMS δεν θα εκτελεστεί με αυτήν)                                                |
| **Εικόνα**                 |                                                                                                                                                 |
|                           | Απαιτεί την PHP `ext/gd`                                                                                                                         |
|                           | Απαιτεί την PHP `ext/fileinfo`                                                                                                                   |
| **Συνεδρία**               |                                                                                                                                                 |
| APC                       | Απαιτεί την PHP `ext/apc` σε PHP 5.3 ή 5.4, την `ext/apcu` σε PHP 5.5 ή 5.6, δεν υποστηρίζεται σε PHP 7.x (Σημείωση: ΑΥΤΟ ΧΡΕΙΑΖΕΤΑΙ ΕΛΕΓΧΟ)               |
| Memcache                  | Απαιτεί την PHP `ext/memcache` και έναν διακομιστή Memcache (Σημείωση: Η επέκταση Memcache δεν είναι συμβατή με την PHP 7.x)                               |
| Memcached                 | Απαιτεί την PHP `ext/memcached` και έναν διακομιστή Memcached                                                                                           |
| Wincache                  | Απαιτεί την PHP `ext/wincache` (μόνο για Windows)                                                                                                    |
| XCache                    | Απαιτεί την PHP `ext/xcache`                                                                                                                     |
| **ΠΡΟΑΙΡΕΤΙΚΕΣ ΒΕΛΤΙΩΣΕΙΣ** |                                                                                                                                                 |
| **Συμβολοσειρά**                |                                                                                                                                                 |
| mbstring                  | Ενεργοποιήστε την PHP `ext/mbstring`, ώστε η βιβλιοθήκη phputf8 να χρησιμοποιεί εγγενείς συναρτήσεις                                                                     |

*Μεταφράστηκε από το openai.com*