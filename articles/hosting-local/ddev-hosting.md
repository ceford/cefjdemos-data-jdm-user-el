<!--
{
    "source": "https://jdocmanual.org/",
    "title": "\u03a6\u03b9\u03bb\u03bf\u03be\u03b5\u03bd\u03af\u03b1 DDEV: Mac",
    "description": "\u039c\u03ac\u03b8\u03b5\u03c4\u03b5 \u03c0\u03ce\u03c2 \u03bd\u03b1 \u03c1\u03c5\u03b8\u03bc\u03af\u03c3\u03b5\u03c4\u03b5 \u03ad\u03bd\u03b1\u03bd \u03c6\u03bf\u03c1\u03b7\u03c4\u03cc \u03c5\u03c0\u03bf\u03bb\u03bf\u03b3\u03b9\u03c3\u03c4\u03ae \u03b3\u03b9\u03b1 \u03b1\u03bd\u03ac\u03c0\u03c4\u03c5\u03be\u03b7 \u03ba\u03b1\u03b9 \u03b4\u03bf\u03ba\u03b9\u03bc\u03ad\u03c2 Joomla \u03bc\u03b5 \u03ba\u03bf\u03bd\u03c4\u03ad\u03b9\u03bd\u03b5\u03c1 DDEV \u03ba\u03b1\u03b9 Docker, \u03c0\u03bf\u03c5 \u03b5\u03c0\u03b9\u03c4\u03c1\u03ad\u03c0\u03bf\u03c5\u03bd \u03c4\u03b7 \u03b3\u03c1\u03ae\u03b3\u03bf\u03c1\u03b7 \u03b1\u03bb\u03bb\u03b1\u03b3\u03ae \u03c4\u03b7\u03c2 \u03ad\u03ba\u03b4\u03bf\u03c3\u03b7\u03c2 PHP, \u03c4\u03b7\u03c2 \u03b2\u03ac\u03c3\u03b7\u03c2 \u03b4\u03b5\u03b4\u03bf\u03bc\u03ad\u03bd\u03c9\u03bd \u03ba\u03b1\u03b9 \u03c4\u03bf\u03c5 \u03b4\u03b9\u03b1\u03ba\u03bf\u03bc\u03b9\u03c3\u03c4\u03ae Web ",
    "author": ""
}
-->

## Υπόβαθρο

Δεν είναι πρακτικό να φιλοξενείτε έναν δημόσιο ιστότοπο σε φορητό υπολογιστή! Ωστόσο, πολλοί προγραμματιστές ιστοτόπων χρησιμοποιούν φορητό ή επιτραπέζιο υπολογιστή για δοκιμές και πειραματισμούς. Αυτό μπορεί να γίνει δωρεάν και δεν είναι δύσκολο για όποιον είναι πρόθυμος να μάθει. Αυτό το άρθρο παρουσιάζει τα βασικά βήματα. Προσοχή όμως: μπορεί να συναντήσετε πολλά άλλα άρθρα σχετικά με αυτό το θέμα, ορισμένα από τα οποία περιγράφουν παρωχημένες τεχνολογίες!

Στο τέλος, θα μπορείτε να δημιουργείτε όσους ιστοτόπους χρειάζεστε για σκοπούς δοκιμών και ανάπτυξης. Όταν μείνετε ικανοποιημένοι, μπορείτε να αναπτύξετε έναν ιστότοπο ανάπτυξης σε έναν δημόσιο διακομιστή Web. Αυτό το μέρος δεν καλύπτεται εδώ.

Το περιεχόμενο του άρθρου βασίζεται στα βήματα που απαιτούνται για την εγκατάσταση σε ένα Macbook Pro. Θα πρέπει να είναι πολύ παρόμοια σε έναν υπολογιστή Windows ή Linux.

### Ευχαριστίες

Αυτό το άρθρο βασίζεται σε παρουσιάσεις που έγιναν από τον René Kreijveld στο 2026 Joomla World Conference και στο Joomla User Group London (Νοέμβριος 2026). Ορισμένες αναφορές:

- [DDEV](https://ddev.com/): Περιβάλλοντα ανάπτυξης PHP και Node.js βασισμένα στο Docker
- [ddev-joomla](https://code.kreijveld.com/renekreijveld/ddev-joomla): Σενάρια Bash για την υποστήριξη του Joomla στο DDEV
- [DDevUI](https://github.com/shiv122/ddev-ui): Μια καλοσχεδιασμένη εφαρμογή υπολογιστή πολλαπλών πλατφορμών για τη διαχείριση τοπικών περιβαλλόντων ανάπτυξης DDEV — όλα όσα κάνει το ddev CLI, μέσα από ένα όμορφα σχεδιασμένο περιβάλλον χρήστη. 
- [JWC26 Slides](https://us.list-manage.com/Ndc6Qb5YBGy?e=a88658a555&c2id=b04f3e04fc4297f655d67625b31cf25b&m=TRmKJynz6liF7Ml2rzDVm58MEFhV6rD255g_EmZuqwcgXBCxo7t_tHT63zh0): Ανάπτυξη Joomla με DDEV

## Τι είναι το DDEV και πώς να το εγκαταστήσετε

Το DDEV είναι μια πλατφόρμα ανάπτυξης βασισμένη στο Docker, για PHP και Node.js, που παρέχει απομονωμένα περιβάλλοντα ανά έργο, όπως εκδόσεις της PHP και της βάσης δεδομένων.

- Το DDEV είναι δωρεάν ...
- Οι οδηγίες είναι διαθέσιμες [online](https://ddev.com/get-started).

![Ιστότοπος DDEV](../../../en/images/hosting-local/ddev-hosting/01-ddev-site.png)

Μην ανησυχείτε αν έχετε ήδη εγκατεστημένο διακομιστή Web, βάσεις δεδομένων και PHP. Το DDEV δεν θα παρεμβαίνει σε αυτά.

### 1. Εγκαταστήστε το Orbstack Docker Provider με το Homebrew

Το Homebrew είναι ένας δωρεάν διαχειριστής πακέτων ανοιχτού κώδικα για macOS (και Linux/WSL), ο οποίος εγκαθιστά, ενημερώνει και αφαιρεί λογισμικό και εργαλεία ανάπτυξης από το Terminal χρησιμοποιώντας την εντολή brew. Επιλύει σύνθετες αλυσίδες εξαρτήσεων και αυτοματοποιεί τη διαχείριση λογισμικού μέσω μεμονωμένων εντολών στο τερματικό. Εγκαθιστά τα πακέτα στη δική του δομή καταλόγων — συνήθως στο /opt/homebrew σε Mac με Apple Silicon ή στο /usr/local σε Mac με Intel — χωρίς να διασκορπίζει αρχεία σε όλο το σύστημά σας. Δείτε τον [Ιστότοπο του Homebrew](https://brew.sh/) για περισσότερες πληροφορίες και οδηγίες εγκατάστασης.

Το OrbStack είναι μια ελαφριά εφαρμογή macOS που εκτελεί κοντέινερ Docker, εικονικές μηχανές Linux και συστάδες Kubernetes ενός κόμβου, με μικρότερη επιβάρυνση μνήμης και CPU από το Docker Desktop. Είναι μια εφαρμογή μόνο για Mac, η οποία δεν είναι δωρεάν για επαγγελματική χρήση. Άλλες πλατφόρμες διαθέτουν άλλες επιλογές. Για να το εγκαταστήσετε με το Homebrew:

```
brew install orbstack docker
```

Έτσι εμφανίζεται ως εφαρμογή:

![Στιγμιότυπο οθόνης του Orbstack](../../../en/images/hosting-local/ddev-hosting/02-orbstack.png)

### 2. Επιβεβαιώστε ότι το docker είναι εγκατεστημένο

```
docker version

*Response:*
Client: Docker Engine - Community
    Version:           29.10.0
    ...
Server: Docker Engine - Community
    Engine:
    Version:          29.8.2
...
```

### 3. Εγκαταστήστε το DDEV

```
brew install ddev/ddev/ddev
...
```

### 4. Δημιουργήστε μια τοπική CA

```
mkcert -install
    ... problem, so
brew install nss (and do mkcert -install again)
```

### 5. Δημιουργήστε έναν κατάλογο για όλα τα έργα

```
cd ~
mkdir ddev
```

### 6. Δημιουργήστε έναν κατάλογο για το πρώτο έργο

```
mkdir ddev/jdev1
```

### 7. Μεταβείτε στον κατάλογο του έργου

```
cd ddev/jdev1
```

### 8. Ρυθμίστε το έργο

```
ddev config
    ...
    Use project root as site root and joomla as a project type
```

### 9. Εκκινήστε το έργο

```
ddev start
```

### 10. Εκκινήστε το έργο

Αυτό ενεργοποιεί το προτιμώμενο πρόγραμμα περιήγησης και ανοίγει μια καρτέλα στον ρυθμισμένο ιστότοπο.

```
ddev launch (this will throw a 403 error because Joomla has not been installed)
```

### 11. Λήψη του Joomla

Υπάρχουν δύο τρόποι για να το κάνετε:

- Λήψη της τελευταίας έκδοσης του Joomla για εγκατάσταση από έναν κανονικό χρήστη
```
curl -sL https://www.joomla.org/latest > joomla.zip
unzip -q -o joomla.zip && rm $_
ddev config
ddev launch
```

- Κλωνοποίηση του αποθετηρίου του Joomla για μια έκδοση κατάλληλη για δοκιμές, όπου απαιτούνται αλλαγές σε Javascript και CSS. Αλλά πρώτα εγκαταστήστε το git.
```
cd ..
git clone https://github.com/joomla/joomla-cms.git
mv joomla-cms jdev2
cd jdev2
... Follow the instructions in the joomla-cms repository README

ddev config
ddev launch
```

### 12. Εγκαταστήστε το Joomla

Αυτή είναι η κανονική ακολουθία εγκατάστασης, με τη διαφορά ότι και τα τέσσερα διαπιστευτήρια της βάσης δεδομένων είναι **db**.

Τώρα έχετε έναν πλήρως λειτουργικό ιστότοπο Joomla!

## ddev-joomla

Πρόκειται για ένα σύνολο σεναρίων πολλαπλών πλατφορμών, διαθέσιμων σε κάθε έργο Joomla του DDEV. Περιβάλλει επαναλαμβανόμενες εργασίες σε μεμονωμένες εντολές. Παραδείγματα περιλαμβάνουν τη δημιουργία νέου ιστοτόπου, την αλλαγή έκδοσης PHP, τα αντίγραφα ασφαλείας και άλλα. Είναι ανοιχτού κώδικα και ενημερώνεται αυτόματα.

### Εγκατάσταση

```
sudo /bin/zsh -c "$(curl -fsSL https://code.kreijveld.com/renekreijveld/ddev-joomla/raw/branch/main/installer/ddev-joomla-installer.sh)"
```

Αλλάξτε την ιδιοκτησία του .config/ddevjoomla/config ώστε να αντιστοιχεί στον χρήστη.

Για περισσότερες λεπτομέρειες, ανατρέξτε στις [Οδηγίες εγκατάστασης](https://code.kreijveld.com/renekreijveld/ddev-joomla/wiki/1.-Installation). Αυτό είναι ένα παράδειγμα εντολής μίας γραμμής για την εγκατάσταση ενός νέου ιστότοπου:

```
jaddsite -n joomlademo -p 8.5 -j -a
... 
    Where 
    -n = sitename
    -p = php version
    -j = download and install joomla
    -a = add Adminer (db management tool)
```

Η πλήρης λίστα των εργαλείων:

```
jddev 3.6, written by René Kreijveld.
Overview of all available ddev-joomla scripts.

jaddsite -- Add a new Joomla site to DDEV.
jdelsite -- Permanently delete a DDEV Joomla website and its files.
jclone -- Clone an existing DDEV Joomla project to a new project name.
jphpswitch -- Switch the PHP version of an existing DDEV Joomla project.
jlatest -- Download and extract a Joomla release into the current folder.
jdbdump -- Export the DDEV database to a SQL dump file.
jdbdumpall -- Export the DDEV database of all Joomla projects to SQL dump files.
jdbdumptable -- Export one table from the DDEV database to a SQL dump file.
jdbimp -- Import a SQL dump file into the DDEV database.
jbackup -- Full backup of a Joomla site (database dump + archive).
jbackupall -- Full backup of all DDEV Joomla projects (database dump + archive).
jxdb -- Displays xdebug status and enables or disables xdebug.
jddev-vsc-xdb -- Show the default VSCode launch.json for debugging with Xdebug.
joomlainfo -- Displays info about the Joomla project and shows DDEV description.
jsetconfig -- Set the essential DDEV values in the configuration.php of the current Joomla site.
jlistjoomlas -- List all Joomla sites found under the configured root folder.
gosite -- Navigate to the document root of a Joomla site.
setrights -- Set correct file (644) and folder (755) permissions recursively.
jddev-update -- Update all ddev-joomla scripts from the ddev-joomla repository main branch.
jddev-status -- Show the ddev-joomla configuration and the state of the installation.
```

Ένα παράδειγμα: αλλάξτε την έκδοση της PHP και, στη συνέχεια, ελέγξτε με το `joomlainfo`:

![στιγμιότυπο οθόνης των δεδομένων του joomlainfo](../../../en/images/hosting-local/ddev-hosting/04-joomlainfo.png)

## DDevUI

Αυτή είναι μια προαιρετική γραφική διεπαφή για τη διαχείριση τοπικών περιβαλλόντων ανάπτυξης DDEV — *ό,τι κάνει το CLI του ddev, μέσα από ένα όμορφα σχεδιασμένο περιβάλλον χρήστη*.

### Εγκατάσταση του DDevUI

```
brew install --cask shiv122/tap/ddevui
```

Στη συνέχεια, εκκινήστε το από τη λίστα των διαθέσιμων εφαρμογών.

![στιγμιότυπο οθόνης του ddevui](../../../en/images/hosting-local/ddev-hosting/03-ddevui.png)

## Αποσφαλμάτωση με το Xdebug

Η αποσφαλμάτωση περιλαμβάνει τον ορισμό ενός σημείου διακοπής στον κώδικα με το αγαπημένο σας IDE και, στη συνέχεια, την εκτέλεση του κώδικα μέχρι εκείνο το σημείο με τη φόρτωση μιας ιστοσελίδας. Εντολές για τη λήψη της κατάστασης και την ενεργοποίηση ή απενεργοποίηση του xdebug:
```
jxdb
    response: xdebug disabled
jxdb on
    response: Enabled xdebug
jxdb off
    reponse: Disabled xdebug
```

Στη ρίζα του έργου, δημιουργήστε έναν φάκελο .vscode και ένα αρχείο launch.json. Δημιουργήστε τα περιεχόμενα με το `jddev-vsc-xdb` και επικολλήστε το αποτέλεσμα στο αρχείο launch.json. Ορίστε ένα σημείο διακοπής στο VSCode, θυμηθείτε να ορίσετε το `jxdb on` και να φορτώσετε ξανά την κατάλληλη σελίδα. Η εκτέλεση θα πρέπει να σταματήσει στο σημείο διακοπής.

## Πρόσθετα

Το DDEV διαθέτει πολλά πρόσθετα εργαλεία. Υπάρχει μεγάλη πιθανότητα να χρειαστείτε ένα εργαλείο διαχείρισης βάσεων δεδομένων, όπως το phpMyAdmin ή το Adminer. Για την πλήρη λίστα των εργαλείων:

```
ddev add-on list | more
    response: paged table of add-ons
ddev add-on list | grep phpMyAdmin
    response: │ ddev/ddev-phpmyadmin │ Web-based phpMyAdmin interface for MySQL, │

# in the root of a site:
ddev add-on get ddev/ddev-phpmyadmin
    response: 
    ...
    You can now use 'ddev phpmyadmin' to launch PhpMyAdmin
    ...
ddev phpmyadmin
    response: a few seconds and phpMyAdmin appears in a new browser tab
```

## Δοκιμή email

Το Mailpit είναι εγκατεστημένο στο DDEV από προεπιλογή. Για να το εκκινήσετε:

```
ddev mailpit
    response: a browser tab opens with the Mailpit GUI.
```

Μεταβείτε στη σελίδα Παγκόσμια διαμόρφωση στον ιστότοπό σας Joomla και στείλτε ένα δοκιμαστικό μήνυμα με τις προεπιλεγμένες ρυθμίσεις. Στη συνέχεια, μεταβείτε στην καρτέλα Mailpit και βεβαιωθείτε ότι το δοκιμαστικό μήνυμα έχει φτάσει.

*Μετάφραση από το openai.com*

