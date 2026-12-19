<!--
{
    "source": "https://docs.joomla.org/J4.x:Setting_Up_Your_Local_Environment",
    "title": "\u03a1\u03cd\u03b8\u03bc\u03b9\u03c3\u03b7 \u03c4\u03bf\u03c0\u03b9\u03ba\u03bf\u03cd \u03c0\u03b5\u03c1\u03b9\u03b2\u03ac\u03bb\u03bb\u03bf\u03bd\u03c4\u03bf\u03c2",
    "description": " ",
    "author": ""
}
-->

Από το Joomla! 4 έχουμε αλλάξει τη διαδικασία ανάπτυξης. Δεν είναι πλέον
δυνατό να κλωνοποιήσετε το αποθετήριο και να έχετε μια λειτουργική εγκατάσταση
του Joomla. Ακολουθούμε τις βέλτιστες πρακτικές και υλοποιούμε μια διαδικασία
δημιουργίας για το CMS.

## Οδηγός γρήγορης εκκίνησης

Τα βήματα για τη ρύθμιση του περιβάλλοντος ανάπτυξής σας εξαρτώνται από το
λειτουργικό σας σύστημα. Δεν μπορούμε να γράψουμε τεκμηρίωση για κάθε
λειτουργικό σύστημα (OS), επομένως χρησιμοποιήστε την αγαπημένη σας μηχανή
αναζήτησης για να βρείτε έναν οδηγό.

### Εργαλεία που χρειάζεστε

1.  PHP - βασικά το ίδιο που χρειάζεστε για την εκτέλεση ενός ιστότοπου Joomla, αλλά
    χρειάζεστε την έκδοση PHP CLI (διεπαφή γραμμής εντολών). (Δείτε τη
    σελίδα [Ρύθμιση ενός διακομιστή LAMPP για ανάπτυξη PHP](https://docs.joomla.org/Special:MyLanguage/Configuring_a_LAMPP_server_for_PHP_development "Special:MyLanguage/Configuring a LAMPP server for PHP development").)
2.  Composer - για τη διαχείριση των εξαρτήσεων PHP του Joomla. Για βοήθεια
    σχετικά με την εγκατάσταση του Composer, διαβάστε την τεκμηρίωση
    στη διεύθυνση <a href="https://getcomposer.org/doc/00-intro.md" class="external free"
    target="_blank"
    rel="nofollow noreferrer noopener">https://getcomposer.org/doc/00-intro.md</a>.
3.  Node.js - για τη μεταγλώττιση των αρχείων JavaScript και SASS του Joomla. Για βοήθεια
    σχετικά με την εγκατάσταση του Node.js, ακολουθήστε τις οδηγίες που είναι διαθέσιμες
    στη διεύθυνση <a href="https://nodejs.org/en/" class="external free" target="_blank"
    rel="nofollow noreferrer noopener">https://nodejs.org/en/</a>. Σημειώστε ότι
    θα χρειαστείτε NodeJS 12 ή νεότερο για να εγκαταστήσετε το Joomla.
4.  Git - για τη διαχείριση εκδόσεων.

### Βήματα για τη ρύθμιση του τοπικού περιβάλλοντος

1.  Κλωνοποιήστε το αποθετήριο
2.  Κάντε checkout στον κλάδο της πιο πρόσφατης έκδοσης.
3.  Εκτελέστε το `composer install` (composer = διαχειριστής πακέτων για PHP) από τη
    ρίζα του αποθετηρίου git. (Μπορείτε να προσθέσετε το *--ignore-platform-reqs* αν
    δεν έχετε εγκατεστημένο το PHP-LDAP τοπικά και δεν το χρειάζεστε.)
4.  Εκτελέστε το `npm ci` (npm = διαχειριστής πακέτων για JavaScript, η παράμετρος "ci"
    σημαίνει "clean install") από τη ρίζα του αποθετηρίου git.
    (Σημειώστε ότι για αυτό χρειάζεστε npm 10.1.0 ή νεότερο.
    Εκτελέστε `npm install -g npm@lts` για να αναβαθμίσετε την έκδοση του npm
    στην έκδοση LTS.)

Οι χρήστες Linux και OSX μπορούν να ρυθμίσουν το ακόλουθο ψευδώνυμο bash τοποθετώντας
τα παρακάτω μέσα στο αρχείο *~/.bashrc*:

```
    alias jclean="rm -rf administrator/templates/atum/css; \
    rm -rf templates/cassiopeia/css; \
    rm -rf administrator/templates/system/css; \
    rm -rf templates/system/css; \
    rm -rf media/; \
    rm -rf node_modules/; \
    rm -rf libraries/vendor/; \
    rm -f administrator/cache/autoload_psr4.php; \
    rm -rf installation/template/css"
    alias jinstall="jclean; composer install; npm ci"
```

Αυτό θα διαγράψει όλα τα μεταγλωττισμένα αρχεία στο σύστημά σας και θα εκτελέσει μια
νέα εγκατάσταση ως μία εντολή, καλώντας το `jinstall` μέσα στην εγκατάσταση του Joomla.

## Λίγο πιο αναλυτικός οδηγός εκκίνησης

Το Joomla είναι παρόμοιο με πολλά άλλα εργαλεία ιστού στις μέρες μας. Διαθέτει ένα μεγάλο
τμήμα PHP και όλο και περισσότερο κώδικα JavaScript. Ενώ η συγγραφή κώδικα PHP δεν
χρειάζεται ιδιαίτερη προετοιμασία, η JavaScript χρειάζεται πολλά εργαλεία γύρω της. Ο
κύριος λόγος είναι ότι κανείς δεν γράφει κώδικα με τρόπο που να τον κατανοούν όλα τα
προγράμματα περιήγησης, επομένως ο κώδικας χρειάζεται μετατροπή, π.χ. από ES6 σε μια
συμβατή έκδοση JavaScript. Το ίδιο ισχύει και για το CSS. Για το Joomla χρησιμοποιούμε
SASS και αυτό θα μετατραπεί σε εγγενές CSS, ώστε να μπορεί να το κατανοήσει οποιοδήποτε
πρόγραμμα περιήγησης. Το μειονέκτημα είναι ότι η ρύθμιση ενός περιβάλλοντος ανάπτυξης είναι
λίγο πιο περίπλοκη, όμως τα εργαλεία κάνουν τη συγγραφή κώδικα πιο άνετη. Χάρη στους
μηχανισμούς παρακολούθησης και την αυτόματη επαναφόρτωση του προγράμματος περιήγησης,
μπορείτε να βλέπετε τις αλλαγές σας σε πραγματικό χρόνο.

### PHP

Αρκεί να εκτελέσετε το `composer install`, καθώς αυτό θα εγκαταστήσει τις εξαρτήσεις PHP
που είναι αποθηκευμένες στο αρχείο *composer.lock*. Μπορείτε να το κάνετε όσες φορές
θέλετε. Θα εγκαθιστά μόνο νέα πακέτα όταν αλλάξει το αρχείο *composer.lock*. Μην εκτελείτε
το `composer update`, καθώς αυτό θα ενημερώσει όλα τα πακέτα σε νεότερες εκδόσεις και θα
ενημερώσει το αρχείο *composer.lock*.

**Σημείωση:** Ίσως χρειαστεί να εκτελέσετε το `composer install` με την επιλογή
`--ignore-platform-reqs` για να αγνοήσετε τις απαιτήσεις πλατφόρμας που καθορίζονται
στο Composer. Δηλαδή, αν δεν έχετε εγκατεστημένη την επέκταση LDAP της PHP.

### Δέσμες ενεργειών Node/npm

Το Node.js συνοδεύεται από έναν διαχειριστή πακέτων που ονομάζεται NPM (κατά κάποιον τρόπο
παρόμοιο με το Composer). Το NPM διαθέτει μια εντολή `run` και έχουμε προετοιμάσει ορισμένες
δέσμες ενεργειών για να κάνουμε τη ζωή σας ευκολότερη. Πρέπει να εκτελείτε τις εντολές από
τη ρίζα του αποθετηρίου όταν έχετε αλλάξει αρχεία JS ή SASS. Προηγουμένως χρειαζόταν να
εκτελέσετε μία φορά το `npm ci`, για να εγκαταστήσετε τις εξαρτήσεις.

#### npm run build:css (έως το Joomla 6.1)

Θα μεταγλωττίσει τα αρχεία SASS σε CSS και θα δημιουργήσει επίσης τα αρχεία με ελαχιστοποιημένο μέγεθος.

#### npm run build:js (έως το Joomla 6.1)

Θα μεταγλωττίσει και θα μετατρέψει τα αρχεία JavaScript στη σωστή μορφή και θα δημιουργήσει
αρχεία με ελαχιστοποιημένο μέγεθος.

#### Από το Joomla 6.2 χρησιμοποιήστε τις ακόλουθες εντολές:

- npm run build -- -n <extension> για να δημιουργήσετε ξανά μια συγκεκριμένη επέκταση 
- εκτελέστε το npm run builders-list για να βρείτε το όνομα της επέκτασης
- npm run build -- --all για να δημιουργήσετε ξανά τα πάντα

## Πιθανά προβλήματα

Κατά την εκτέλεση της εντολής composer install ενδέχεται να αντιμετωπίσετε αυτά τα σφάλματα

```
    Problem 1
        - Installation request for joomla/ldap 2.0.0-beta -> satisfiable by joomla/ldap[2.0.0-beta].
        - joomla/ldap 2.0.0-beta requires ext-ldap * -> the requested PHP extension ldap is missing from your system.
    Problem 2
        - Installation request for symfony/ldap v5.1.5 -> satisfiable by symfony/ldap[v5.1.5].
        - symfony/ldap v5.1.5 requires ext-ldap * -> the requested PHP extension ldap is missing from your system.
```

Η λύση είναι να εκτελέσετε την εντολή composer install με την
επιλογή `--ignore-platform-reqs` για να αγνοήσετε τις απαιτήσεις πλατφόρμας
που καθορίζονται στο Composer. Αυτό ισχύει, για παράδειγμα, αν δεν έχετε εγκαταστήσει
την επέκταση LDAP της PHP.

```
    composer install --ignore-platform-reqs
```

Αν λάβετε ένα σφάλμα σύνδεσης όπως αυτό που εμφανίζεται παρακάτω, διαγράψτε
το αρχείο `administrator/cache/autoload_psr4.php`.

![οθόνη σφάλματος σύνδεσης του Joomla 4](../../../en/images/hosting-local/local-environment-setup/01-joomla-4-login-error-screen.png)

*Μεταφράστηκε από το openai.com*