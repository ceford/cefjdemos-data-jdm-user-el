<!--
{
    "source": "https://docs.joomla.org/J4.x:Using_the_CLI",
    "title": "\u03a7\u03c1\u03ae\u03c3\u03b7 \u03c4\u03bf\u03c5 CLI",
    "description": " ",
    "author": ""
}
-->

## Η διεπαφή γραμμής εντολών (CLI)

Εάν έχετε πρόσβαση σε τερματικό στον διακομιστή όπου εκτελείται ο ιστότοπός σας, μπορείτε να
χρησιμοποιήσετε το Joomla CLI για να εκτελείτε συνήθεις εργασίες χωρίς να χρειάζεται να χρησιμοποιείτε
διαπιστευτήρια σύνδεσης χρήστη του Joomla. Ακόμη και χωρίς πρόσβαση σε τερματικό, όπως
σε ορισμένους λογαριασμούς φιλοξενίας με κοινόχρηστο διακομιστή, μπορείτε να εκτελείτε εντολές CLI χρησιμοποιώντας εργασίες cron.
Οι εντολές CLI είναι συχνά ταχύτερες ή πιο εύχρηστες από τις αντίστοιχες
που εκτελούνται μέσω της διεπαφής διαχείρισης του Joomla (ή του cPanel).
Η δημιουργία αντιγράφων ασφαλείας του ιστότοπου και ο ορισμός του ιστότοπου ως εκτός σύνδεσης/σε σύνδεση είναι παραδείγματα για τα οποία μπορεί
να προτιμάτε να χρησιμοποιείτε το CLI.

Ο πυρήνας του Joomla διαθέτει περίπου 30 χρήσιμες εντολές και μπορείτε να προσθέσετε περισσότερες με
πρόσθετες επεκτάσεις. Για παράδειγμα, θα μπορούσατε να ανακτήσετε εξωτερικά δεδομένα
όπως δεδομένα γεωεντοπισμού ή συναλλαγματικών ισοτιμιών για ένα προσαρμοσμένο στοιχείο.

## Χρήση του CLI

Το CLI χρησιμοποιείται με την κλήση του εκτελέσιμου αρχείου php της γραμμής εντολών. Αυτό είναι
συχνά διαφορετικό από εκείνο που χρησιμοποιείται από έναν διακομιστή ιστού, όπως ο Apache. Εάν
χρησιμοποιείτε μια εργασία cron, ενδέχεται να πρέπει να παρέχετε την πλήρη διαδρομή προς το εκτελέσιμο αρχείο php, όπως εδώ:

    /usr/local/bin/php /home/username/public_html/[optional subfolder]/cli/joomla.php

Διαφορετικά, όταν χρησιμοποιείτε τη γραμμή εντολών του τερματικού, μεταβείτε στον κατάλογο cli του
Joomla και ξεκινήστε εκτελώντας την εντολή χωρίς παραμέτρους:

    cd /home/username/public_html/[optional subfolder]/cli
    php joomla.php

![Λίστα εντολών](../../../en/images/command-line-interface/using-the-cli/01-cli-command-list.png)

Και δοκιμάστε μερικές εντολές βοήθειας για να εξοικειωθείτε με το τι να περιμένετε:

    php joomla.php help
    php joomla.php list
    php joomla.php help cache:clean
    php joomla.php help config:get

Κάθε περιγραφή βοήθειας και συμβολοσειρά χρήσης είναι ενσωματωμένη στα
αρχεία της βιβλιοθήκης Console ή σε πρόσθετα τρίτων κατασκευαστών.

Δοκιμάστε μερικές απλές εντολές ενεργειών:

    php joomla.php config:get debug
    php joomla.php cache:clean
    php joomla.php site:down
    php joomla.php site:up

## Επιλογές

Εάν καλείτε εντολές από ένα cron, ενδέχεται να μην θέλετε να εμφανίζεται καμία
έξοδος:

    php joomla.php -q cache:clean

Σημειώστε ότι οι επιλογές μπορούν να χρησιμοποιούν κενό ή το σύμβολο =, αλλά οι μεταβλητές πρέπει να χρησιμοποιούν το σύμβολο =
:

    php joomla.php session:gc --application administrator
    php joomla.php session:gc --application=administrator

    php joomla.php config:set debug=true

## Εντολές

Μια σύντομη επεξήγηση κάθε βασικής εντολής.

### Cache

Διαγράψτε τις ληγμένες εγγραφές από την προσωρινή μνήμη του συστήματος:

    php joomla.php cache:clean --help
    php joomla.php cache:clean

![Έξοδος εκκαθάρισης προσωρινής μνήμης](../../../en/images/command-line-interface/using-the-cli/02-cli-cache-clean.png)

php joomla.php cache:clean expired

![Έξοδος εκκαθάρισης ληγμένων εγγραφών προσωρινής μνήμης](../../../en/images/command-line-interface/using-the-cli/03-cli-cache-clean-expired.png)

### Config

Λάβετε ή ορίστε μια μεταβλητή διαμόρφωσης, μία από τις μεταβλητές στο
configuration.php ή μια ομάδα μεταβλητών. Οι έγκυρες ομάδες είναι db, session,
mail,

    php joomla.php config:get debug --help
    php joomla.php config:get debug

![Έξοδος λήψης διαμόρφωσης debug](../../../en/images/command-line-interface/using-the-cli/04-cli-get-debug.png)

php joomla.php config:set debug=true

![Έξοδος ορισμού διαμόρφωσης](../../../en/images/command-line-interface/using-the-cli/05-cli-set-debug.png)

php joomla.php config:get --group session

![Έξοδος λήψης της ομάδας session από τη διαμόρφωση](../../../en/images/command-line-interface/using-the-cli/06-cli-config-get-group-session.png)

### Core

Ελέγξτε για ενημερώσεις ή ενημερώστε το Joomla.

    php joomla.php core:check-updates --help
    php joomla.php core:check-updates

![Έξοδος ελέγχου ενημερώσεων πυρήνα](../../../en/images/command-line-interface/using-the-cli/07-cli-check-updates.png)

php joomla.php core:update --help
    php joomla.php core:update

![Έξοδος ενημέρωσης πυρήνα](../../../en/images/command-line-interface/using-the-cli/08-cli-core-update.png)

### Database

Εξαγάγετε ή εισαγάγετε τη βάση δεδομένων. Μπορείτε να εξαγάγετε ή να εισαγάγετε όλους τους πίνακες ή έναν
επιλεγμένο πίνακα. Μην χρησιμοποιείτε αυτήν τη δυνατότητα για την εισαγωγή όλων των πινάκων ενός
πολύγλωσσου ιστότοπου. Υπάρχει ένα πρόβλημα που θα μπορούσε να διακόψει πλήρως τη λειτουργία της Έξυπνης αναζήτησης.

    php joomla.php database:export --help
    php joomla.php database:export --table f4rc2_banners --folder /home/username/tmp/mydb (one table)
    php joomla.php database:export --folder /home/username/tmp/mydb (all tables)

    php joomla.php database:import --help
    php joomla.php database:import --table /home/username/tmp/mydb/f4rc2_banners (one table)
    [ERROR] The /home/username/tmp/mydb/f4rc2_banners.xml file does not exist.
    php joomla.php database:import --folder /home/username/tmp/mydb (all tables in this folder)

### Επεκτάσεις

Καταγράψτε, ανακαλύψτε, εγκαταστήστε ή καταργήστε επεκτάσεις.

    php joomla.php extension:list --help
    php joomla.php extension:list
    php joomla.php extension:list --type component
    php joomla.php extension:list --type file
    php joomla.php extension:list --type language
    php joomla.php extension:list --type library
    php joomla.php extension:list --type module
    php joomla.php extension:list --type package
    php joomla.php extension:list --type plugin
    php joomla.php extension:list --type template

    php joomla.php extension:discover --help
    php joomla.php extension:discover
    php joomla.php extension:discover:list
    php joomla.php extension:discover:install --eid=

    php joomla.php extension:install --help
    php joomla.php extension:install --path=
    php joomla.php extension:install --url=

    php joomla.php extension:remove --help
    php joomla.php extension:remove

### Ευρετήριο

Εκκαθαρίζει και αναδημιουργεί το ευρετήριο (τα φίλτρα αναζήτησης διατηρούνται).

    php joomla.php finder:index --help
    php joomla.php finder:index
    php joomla.php finder:index purge

![Έξοδος της εκκαθάρισης του ευρετηρίου εύρεσης](../../../en/images/command-line-interface/using-the-cli/09-cli-finder-index-purge.png)

### Προγραμματιστής

Καταγράψτε, αλλάξτε την κατάσταση ή εκτελέστε προγραμματισμένες εργασίες.

    php joomla.php scheduler:list --help
    php joomla.php scheduler:list

    php joomla.php scheduler:state --help
    php joomla.php scheduler:state (διαδραστική προτροπή για το αναγνωριστικό εργασίας)

    php joomla.php scheduler:run --help
    php joomla.php scheduler:run --id ID
    php joomla.php scheduler:run --all

### Συνεδρία

Εκτελέστε τη συλλογή απορριμμάτων της συνεδρίας.

    php joomla.php session:gc --help
    php joomla.php session:gc
    php joomla.php session:gc --application administrator

    php joomla.php session:metadata:gc --help
    php joomla.php session:metadata:gc

### Ιστότοπος

Θέτει τον ιστότοπο εκτός σύνδεσης ή σε σύνδεση.

    php joomla.php site:down --help
    php joomla.php site:down

    php joomla.php site:up --help
    php joomla.php site:up

### Ενημέρωση

Ελέγχει για εκκρεμείς ενημερώσεις επεκτάσεων. Καταργεί παλιά αρχεία που θα έπρεπε
να έχουν διαγραφεί κατά τη διάρκεια μιας ενημέρωσης του Joomla.

    php joomla.php update:extensions:check --help
    php joomla.php update:extensions:check

    php joomla.php update:joomla:remove-old-files --help
    php joomla.php update:joomla:remove-old-files

![Έξοδος της αφαίρεσης παλιών αρχείων του Joomla κατά την ενημέρωση](../../../en/images/command-line-interface/using-the-cli/10-cli-update-remove-old-files.png)

### Χρήστης

Καταγράψτε και διαχειριστείτε χρήστες.

    php joomla.php user:list --help
    php joomla.php user:list

    php joomla.php user:add --help
    php joomla.php user:add --username cinderella --name Cinderella --email cinders@localhost --usergroup Manager (προτροπή για κωδικό πρόσβασης)
    php joomla.php user:add (ζητά δεδομένα)

![Έξοδος της προσθήκης χρήστη με προτροπές](../../../en/images/command-line-interface/using-the-cli/11-cli-add-user.png)

php joomla.php user:addtogroup --help
    php joomla.php user:addtogroup (ζητά δεδομένα)
    php joomla.php user:addtogroup --usernam=cinderella --group=Manager

    php joomla.php user:removefromgroup --help
    php joomla.php user:removefromgroup (ζητά δεδομένα)
    php joomla.php user:removefromgroup --usernam=cinderella --group=Manager

    php joomla.php user:reset-password --help
    php joomla.php user:reset-password (ζητά δεδομένα)
    php joomla.php user:reset-password --username=cinderella (προτροπή για κωδικό πρόσβασης)

    php joomla.php user:delete --help
    php joomla.php user:delete (ζητά το όνομα χρήστη)
    php joomla.php user:delete --username=cinderella (ζητά επιβεβαίωση - y για επιβεβαίωση)

*Μεταφράστηκε από το openai.com*