<!--
{
    "source": "https://docs.joomla.org/Adding_www_to_a_url",
    "title": "\u03a0\u03c1\u03bf\u03c3\u03b8\u03ae\u03ba\u03b7 \u03c4\u03bf\u03c5 www \u03c3\u03b5 \u03bc\u03b9\u03b1 URL",
    "description": " ",
    "author": ""
}
-->

## Κανονικές εκφράσεις Apache .htaccess

Για μια απλή λύση, προσθέστε τα παρακάτω στο αρχείο `.htaccess`:

```bash
    RewriteEngine On
    RewriteCond %{HTTP_HOST} !^(www\.example\.com)?$ [NC]
    RewriteRule (.*) https://www.example.com/$1 [R=301,L]
```

Σε αυτή την περίπτωση, μια URL της μορφής `https://example.com/index.php?item=1` θα
ανακατευθυνθεί στη `https://www.example.com/index.php?item=1`.

Στο παραπάνω παράδειγμα:

* Το `RewriteCond` ορίζει μια συνθήκη ελέγχου.
* Το `%{HTTP_HOST}` χρησιμοποιεί τη μεταβλητή του host από το αίτημα (example.com).
* Το `!` σημαίνει ΟΧΙ και το `^` σημαίνει ΑΡΧΗ — επομένως, δεν ξεκινά με www.example.com
* Τα `(` και `)` καταγράφουν ό,τι βρίσκεται ανάμεσα στις παρενθέσεις για χρήση ως backreference.
* Το `\` μετατρέπει τον επόμενο χαρακτήρα από χαρακτήρα ελέγχου σε πραγματικό χαρακτήρα
* Το `.` συνήθως σημαίνει οποιονδήποτε χαρακτήρα, αλλά όταν προηγείται από `\` σημαίνει τελεία.
* Το `?` καθιστά την αντιστοίχιση προαιρετική
* Το `$` σημαίνει ΤΕΛΟΣ (της προαιρετικής αντιστοίχισης).
* Το `[NC]` σημαίνει No Case, δηλαδή χωρίς διάκριση πεζών-κεφαλαίων.
* Το `RewriteRule` ισχύει αν η url δεν ξεκινά με www.
* Το `(.*)` είναι ένα μοτίβο, σε αυτή την περίπτωση ένας χαρακτήρας που επαναλαμβάνεται 0 ή περισσότερες
    φορές, δηλαδή το τμήμα διαδρομής της URL. Καταγράφεται ως $1.
* Το `https://www.example.com/` είναι η αντικατάσταση για το τμήμα host της URL.
* Το `$1` είναι η καταγεγραμμένη διαδρομή.
* Το `[]` περιέχει σημαίες — οδηγίες για το τι πρέπει να γίνει.
* Το `R=301` είναι μια οδηγία για την αποστολή μιας κεφαλίδας Moved Permanently.
* Το `L` σημαίνει Last in set — αφού έχει βρεθεί αντιστοίχιση, αγνοήστε τυχόν επόμενους κανόνες.

Μια πιο ολοκληρωμένη λύση που διορθώνει ταυτόχρονα αρκετά άλλα ζητήματα
κανονικοποίησης:

    RewriteEngine On
    #
    RewriteCond %{THE_REQUEST} ^[A-Z]{3,9}\ /([^/]+/)*index\.html?\ HTTP/
    RewriteRule ^(([^/]+/)*)index\.html?$ http://www.example.com/$1 [R=301,L]
    #
    RewriteCond %{THE_REQUEST} !^POST
    RewriteCond %{THE_REQUEST} ^[A-Z]{3,9}\ /([^/]+/)*index\.php\ HTTP/
    RewriteCond %{SERVER_PORT}>s ^(443>(s)|[0-9]+>s)$
    RewriteRule ^(([^/]+/)*)index\.php$ http%2://www.example.com/$1 [R=301,L]
    #
    RewriteCond %{HTTP_HOST} !^(www\.example\.com)?$
    RewriteRule (.*) http://www.example.com/$1 [R=301,L]

Αν θέλετε να κατανοήσετε τι σημαίνουν όλα αυτά, μπορείτε να διαβάσετε τα
παρακάτω άρθρα:

* [Εισαγωγή στο Apache mod_rewrite](https://httpd.apache.org/docs/2.4/rewrite/intro.html)
* [Εισαγωγή στις ανακατευθύνσεις .htaccess](https://www.danielmorell.com/guides/htaccess-seo/redirects/introduction-to-redirects)

*Μεταφράστηκε από το openai.com*