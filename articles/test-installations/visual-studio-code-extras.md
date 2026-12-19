<!--
{
    "source": "https://docs.joomla.org/Visual_Studio_Code",
    "title": "\u03a0\u03c1\u03cc\u03c3\u03b8\u03b5\u03c4\u03b1 \u03c4\u03bf\u03c5 Visual Studio Code",
    "description": " ",
    "author": ""
}
-->

## Εισαγωγή

Το [Visual Studio Code](https://code.visualstudio.com/) είναι ένας επεξεργαστής πηγαίου κώδικα 
που αναπτύχθηκε από τη Microsoft για Windows, Linux και macOS (συμπεριλαμβανομένων των Mac με M1). Περιλαμβάνει 
υποστήριξη για αποσφαλμάτωση, ενσωματωμένο έλεγχο Git και GitHub, επισήμανση σύνταξης, έξυπνη συμπλήρωση κώδικα, αποσπάσματα κώδικα και αναδιαμόρφωση κώδικα.

Το κύριο χαρακτηριστικό του επεξεργαστή είναι ότι είναι επεκτάσιμος και διαθέτει μια 
τεράστια συλλογή επεκτάσεων που συντηρούνται από χρήστες και από την ίδια τη Microsoft.

Ως γενική εισαγωγή, αυτή είναι μια παρουσίαση σχετικά με το θέμα
<a href="https://www.renekreijveld.nl/slides/juglondon/vscode.pdf"
rel="nofollow noreferrer noopener">Ανάπτυξη Joomla με το Visual Studio
Code (PDF, 1Mb)</a>, από τον René Kreijveld, προγραμματιστή Joomla της Destiny B.V. Joomla User
Group London, 16 Μαρτίου 2021.

Σε αυτήν τη σελίδα παρουσιάζουμε μια λίστα προτεινόμενων επεκτάσεων για τη ρύθμιση του
VSCode ώστε να υποστηρίζει PHP και Joomla.

Ακολουθεί μια λίστα επεκτάσεων για την υποστήριξη της PHP στο VSCode:

- **PHP Debug** <a
  href="https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-debug"
  rel="nofollow noreferrer noopener">felixfbecker.php-debug</a>. Υποστήριξη αποσφαλμάτωσης
  για PHP με XDebug.
- **phpcs** <a
  href="https://marketplace.visualstudio.com/items?itemName=ikappas.phpcs"
  rel="nofollow noreferrer noopener">ikappas.phpcs</a>. PHP CodeSniffer
  για το Visual Studio Code.
- **PHP Intelephense** <a
  href="https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client"
  rel="nofollow noreferrer noopener">bmewburn.vscode-intelephense-client</a>.
  Ευφυΐα κώδικα PHP για το Visual Studio Code. Εναλλακτικά: *PHP
  IntelliSense* <a
  href="https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense"
  rel="nofollow noreferrer noopener">felixfbecker.php-intellisense</a>
- **PHPUnit** <a
  href="https://marketplace.visualstudio.com/items?itemName=emallin.phpunit"
  rel="nofollow noreferrer noopener">emallin.phpunit</a>. Εκτέλεση δοκιμών PHPUnit
  από το VSCode.
- **phpfmt** <a
  href="https://marketplace.visualstudio.com/items?itemName=kokororin.vscode-phpfmt"
  rel="nofollow noreferrer noopener">kokororin.vscode-phpfmt</a>. Η
  επέκταση phpfmt που έλειπε για το Visual Studio Code. Ο μορφοποιητής phpfmt μπορεί
  να αναλύσει και να μορφοποιήσει ακόμη και ένα αρχείο PHP έκδοσης 4, αν χρειαστεί.
- **php cs fixer** <a
  href="https://marketplace.visualstudio.com/items?itemName=junstyle.php-cs-fixer"
  rel="nofollow noreferrer noopener">junstyle.php-cs-fixer</a>: Σε περίπτωση
  επιλογής του <a href="https://www.php-fig.org/psr/psr-2/"
  rel="nofollow noreferrer noopener">PSR-2: Οδηγός στυλ κωδικοποίησης</a>. Επέκταση
  PHP CS Fixer για το VS Code, μορφοποιητής php, εργαλείο
  καλλωπισμού κώδικα php, μορφοποίηση html.
- **PHP Namespace Resolver** <a
  href="https://marketplace.visualstudio.com/items?itemName=MehediDracula.php-namespace-resolver"
  rel="nofollow noreferrer noopener">MehediDracula.php-namespace-resolver</a>:
  Το PHP Namespace Resolver μπορεί να εισαγάγει και να επεκτείνει την κλάση σας. Μπορείτε επίσης να
  ταξινομήσετε τις εισαγόμενες κλάσεις σας κατά μήκος γραμμής ή με αλφαβητική σειρά.
- **PHP Phan (Analyzer)** <a
  href="https://marketplace.visualstudio.com/items?itemName=TysonAndre.php-phan"
  rel="nofollow noreferrer noopener">tysonandre.php-phan</a>. Phan -
  στατικός αναλυτής για PHP, με ελαχιστοποίηση των ψευδώς θετικών αποτελεσμάτων.
- **phpmd** <a
  href="https://marketplace.visualstudio.com/items?itemName=linyang95.phpmd"
  rel="nofollow noreferrer noopener">linyang95.phpmd</a>. Επέκταση
  του VS Code για php, με χρήση του phpmd.

Το πρωτόκολλο Git υποστηρίζεται εγγενώς στο VSCode. Ωστόσο, υπάρχουν
επεκτάσεις για τη βελτίωση της διαχείρισης κώδικα και αποθετηρίων. Ακολουθεί μια λίστα
προτεινόμενων επεκτάσεων για αυτήν την εργασία:

- **Git History** <a
  href="https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory"
  rel="nofollow noreferrer noopener">donjayamanne.githistory</a>: Ιστορικό
  Git, αναζήτηση και άλλα (συμπεριλαμβανομένου του git log).
- **GitHub** <a
  href="https://marketplace.visualstudio.com/items?itemName=KnisterPeter.vscode-github"
  rel="nofollow noreferrer noopener">KnisterPeter.vscode-github</a>:
  Αυτή η επέκταση vscode ενσωματώνεται με το GitHub.
- **GitHub Pull Requests and Issues** <a
  href="https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github"
  rel="nofollow noreferrer noopener">GitHub.vscode-pull-request-github</a>:
  Ελέγξτε και διαχειριστείτε τα pull requests και τα issues σας στο GitHub απευθείας μέσα από το VS
  Code
- **gitignore** <a
  href="https://marketplace.visualstudio.com/items?itemName=codezombiech.gitignore"
  rel="nofollow noreferrer noopener">codezombiech.gitignore</a>: Μια
  επέκταση για το Visual Studio Code που σας βοηθά να εργάζεστε με
  αρχεία .gitignore.
- **Visual Studio Code Commitizen Support** <a
  href="https://marketplace.visualstudio.com/items?itemName=KnisterPeter.vscode-commitizen"
  rel="nofollow noreferrer noopener">KnisterPeter.vscode-commitizen</a>:
  Αυτή η επέκταση vscode προσθέτει υποστήριξη για το commitizen.

Ακολουθεί μια λίστα επεκτάσεων για την υποστήριξη του Joomla στο VSCode:

- **Joomla Snippets** <a
  href="https://marketplace.visualstudio.com/items?itemName=AnibalSanchez.vs-code-joomla-snippets"
  rel="nofollow noreferrer noopener">anibalsanchez.vs-code-joomla-snippets</a>.
  Αποσπάσματα κώδικα για το Joomla. Συμπεριλαμβάνονται αποσπάσματα κώδικα
  για τα Joomla 3.x και Joomla 4.
- **PHP Getters & Setters** <a
  href="https://marketplace.visualstudio.com/items?itemName=phproberto.vscode-php-getters-setters"
  rel="nofollow noreferrer noopener">phproberto.vscode-php-getters-setters</a>.
  Δημιουργήστε getters και setters PHP από τις ιδιότητες μιας κλάσης.

Ακολουθεί μια λίστα επεκτάσεων για την υποστήριξη απομακρυσμένης ανάπτυξης μέσω SSH:

- **Remote - SSH** <a
  href="https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh"
  rel="nofollow noreferrer noopener">ms-vscode-remote.remote-ssh</a>:
  Η επέκταση Remote - SSH σάς επιτρέπει να χρησιμοποιείτε οποιονδήποτε
  απομακρυσμένο υπολογιστή με διακομιστή SSH ως περιβάλλον ανάπτυξης. Αυτό
  μπορεί να απλοποιήσει σημαντικά την ανάπτυξη και την αντιμετώπιση
  προβλημάτων σε μια μεγάλη ποικιλία περιπτώσεων. Για περισσότερες
  πληροφορίες:
  <a href="https://code.visualstudio.com/docs/remote/ssh-tutorial"
  rel="nofollow noreferrer noopener">Απομακρυσμένη ανάπτυξη μέσω SSH</a>
- **Live Share** <a
  href="https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare"
  rel="nofollow noreferrer noopener">MS-vsliveshare.vsliveshare</a>:
  Το Visual Studio Live Share σάς επιτρέπει να επεξεργάζεστε και να
  αποσφαλματώνετε συνεργατικά με άλλους σε πραγματικό χρόνο, ανεξάρτητα από
  τις γλώσσες προγραμματισμού που χρησιμοποιείτε ή τους τύπους εφαρμογών
  που δημιουργείτε. Σας επιτρέπει να μοιράζεστε άμεσα (και με ασφάλεια) το
  τρέχον έργο σας και, στη συνέχεια, όταν χρειάζεται, να μοιράζεστε
  συνεδρίες αποσφαλμάτωσης, παρουσίες τερματικού, διαδικτυακές εφαρμογές
  localhost, φωνητικές κλήσεις και πολλά άλλα!

Ακολουθεί μια λίστα χρήσιμων επεκτάσεων που συνιστώνται ανεπιφύλακτα για
τη διευκόλυνση της ανάπτυξης:

- **EditorConfig for VS Code** <a
  href="https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig"
  rel="nofollow noreferrer noopener">editorconfig.editorconfig</a>
  Υποστήριξη του EditorConfig για το Visual Studio Code
- **change-case** <a
  href="https://marketplace.visualstudio.com/items?itemName=wmaurer.change-case"
  rel="nofollow noreferrer noopener">wmaurer.change-case</a>: Αλλάξτε
  γρήγορα τη μορφή γραφής (camelCase, CONSTANT_CASE, snake_case κ.λπ.) της
  τρέχουσας επιλογής ή της τρέχουσας λέξης
- **Project Manager** <a
  href="https://marketplace.visualstudio.com/items?itemName=alefragnani.project-manager"
  rel="nofollow noreferrer noopener">alefragnani.project-manager</a>: Σας
  βοηθά να αποκτάτε εύκολα πρόσβαση στα έργα σας, ανεξάρτητα από το πού
  βρίσκονται. Μην ξαναχάσετε αυτά τα σημαντικά έργα.

## Διαμόρφωση αποσφαλμάτωσης PHP

Η επέκταση υποστηρίζει τις πιο συνηθισμένες διαμορφώσεις του PHP
<a href="https://xdebug.org/"
rel="nofollow noreferrer noopener">XDebug</a>. Ενσωματώνει πλήρως όλες τις
δυνατότητες του VSCode για την αποσφαλμάτωση σεναρίων PHP.

Για να διαμορφώσετε την επέκταση, επισκεφθείτε την επίσημη τεκμηρίωση

Ως δείγμα διαμόρφωσης για την αποσφαλμάτωση στο VSCode, ακολουθεί ένα
συνηθισμένο launch.json:

    {
        // Use IntelliSense to learn about possible attributes.
        // Hover to view descriptions of existing attributes.
        // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
        "version": "0.2.0",
        "configurations": [

            {
                "name": "Listen for XDebug",
                "type": "php",
                "request": "launch",

                // Server Remote XDebug Port - 9000 is the default XDebug port
                "port": 9000,

                // Server Remote Path -> Local Project Path
                "pathMappings": {
                    "/app/www": "${workspaceRoot}/www"
                }
            },
            {
                "name": "Launch currently open script",
                "type": "php",
                "request": "launch",
                "program": "${file}",
                "cwd": "${fileDirname}",

                // Local XDebug Port - 9000 is the default XDebug port
                "port": 9000
            }
        ]
    }

Σε σχέση με τη διαμόρφωση launch.json που απαιτεί το
felixfbecker/vscode-php-debug, πρόκειται για τη διαμόρφωση του ίδιου του
PHP XDebug.

Αυτήν τη στιγμή, το περιβάλλον ανάπτυξής σας μπορεί να διαθέτει xdebug-2 ή
xdebug-3. Διαφέρουν ως προς τις απαιτούμενες παραμέτρους. Για να
διαμορφώσετε το PHP XDebug, ακολουθούν οι πιο συνηθισμένες ρυθμίσεις για το
php.ini.

### Διαμόρφωση XDebug 2

[XDebug]
    ;;;;;;;;;;;;;;;;;;;
    ; xdebug-2.9.8
    ;;;;;;;;;;;;;;;;;;;
    xdebug.remote_enable = 1
    xdebug.remote_autostart = 1
    ; xdebug.remote_port = 9000

### Διαμόρφωση XDebug 3

[XDebug]
    ;;;;;;;;;;;;;;;;;;;
    ; xdebug-3.0.0
    ; https://xdebug.org/docs/upgrade_guide
    ;;;;;;;;;;;;;;;;;;;
    xdebug.mode = debug
    xdebug.start_with_request = yes
    xdebug.discover_client_host = true
    ; xdebug.client_port = 9000

Για να μάθετε περισσότερα σχετικά με τον τρόπο με τον οποίο λειτουργεί
εσωτερικά το XDebug για τη σύνδεση με τον Επεξεργαστή, ανατρέξτε στην
[τεκμηρίωση](Xdebug 3 — Documentation).

## Διαμόρφωση phpcs

Για να διαμορφώσετε την επέκταση, επισκεφθείτε την
επίσημη τεκμηρίωση.
Η επέκταση υποστηρίζει τις πιο συνηθισμένες διαμορφώσεις του
<a href="https://pear.php.net/package/PHP_CodeSniffer/"
rel="nofollow noreferrer noopener">PHP_CodeSniffer</a>.

Από προεπιλογή, το PHP_CodeSniffer συνοδεύεται από αρκετά πρότυπα κώδικα. Μόλις
εγκατασταθεί η επέκταση, λειτουργεί με το **PSR2**.

        "phpcs.standard": "PSR2",

Για να διαμορφώσετε την επέκταση ώστε να εφαρμόζει τα **Πρότυπα Κώδικα Joomla!**,
εγκαταστήστε τους κανόνες ακολουθώντας τον
επίσημο οδηγό.
Μόλις εγκατασταθούν τα **Πρότυπα Κώδικα Joomla!**, διαμορφώστε τις Ρυθμίσεις
χρήστη σύμφωνα με αυτό το δείγμα διαμόρφωσης:

        "phpcs.standard": "/home/YOUR-USER/.../Joomla",

## Διαμόρφωση του PHP Intelephense

Για να διαμορφώσετε την επέκταση, επισκεφθείτε την
τεκμηρίωση του intelephense.
Η επέκταση δεν απαιτεί πρόσθετη διαμόρφωση.

Το VSCode παρέχει βασική υποστήριξη για τη γλώσσα PHP. Επομένως, πιθανότατα
είναι καλή ιδέα να απενεργοποιήσετε την προεπιλεγμένη υποστήριξη, ώστε να αποφύγετε διενέξεις:

        // Disable basic suggestions
        "php.suggest.basic": false,

        // To activate code suggestions in comments
        "editor.quickSuggestions": { "comments": true },

Εναλλακτικά, υπάρχει επίσης μια πολύ δημοφιλής επέκταση: **PHP
IntelliSense** <a
href="https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense"
rel="nofollow noreferrer noopener">felixfbecker.php-intellisense</a>
Προηγμένη υποστήριξη αυτόματης συμπλήρωσης και αναδιαμόρφωσης για PHP.

## Διαμόρφωση PHPUnit

Για να διαμορφώσετε την επέκταση, επισκεφθείτε την τεκμηρίωση του vscode phpunit.

Η επέκταση ενσωματώνει το
<a href="https://phpunit.de/"
rel="nofollow noreferrer noopener">PHP Unit</a> με το VSCode, επομένως όλες
οι δυνατότητες του PHP Unit ενσωματώνονται στο VSCode και μπορούν επίσης να
παραμετροποιηθούν για περαιτέρω ενσωμάτωση με το περιβάλλον εργασίας χρήστη.

Αυτό είναι ένα δείγμα διαμόρφωσης της επέκτασης:

        "phpunit.preferRunClassTestOverQuickPickWindow": true,
        "phpunit.driverPriority": [
            "Path",
            "Command",
            "Composer",
            "Phar",
            "Ssh",
            "GlobalPhpUnit"
        ],

## Διαμόρφωση του php cs fixer (μόνο για PSR2)

Για να διαμορφώσετε την επέκταση, επισκεφθείτε την τεκμηρίωση του vscode php cs fixer.
Η επέκταση ενσωματώνει το
<a href="https://github.com/FriendsOfPHP/PHP-CS-Fixer"
rel="nofollow noreferrer noopener">PHP-CS-Fixer</a> με το VSCode, επομένως όλες
οι δυνατότητες του PHP-CS-Fixer ενσωματώνονται στο VSCode και μπορούν επίσης να
παραμετροποιηθούν για περαιτέρω ενσωμάτωση με το περιβάλλον εργασίας χρήστη.

Για την αυτόματη εφαρμογή του PHP-CS-Fixer σε αρχεία PHP, διαμορφώστε τις ρυθμίσεις
χρήστη ως εξής:

        "[php]": {
            "editor.defaultFormatter": "junstyle.php-cs-fixer",
        },
        "php-cs-fixer.onsave": true,

## Διαμόρφωση του PHP Phan (Αναλυτής)

Για να διαμορφώσετε την επέκταση, επισκεφθείτε την
επίσημη τεκμηρίωση.
Αυτό είναι ένα δείγμα διαμόρφωσης της επέκτασης:

        "phan.phpExecutablePath": "/usr/bin/php",
        "phan.analyzedFileExtensions": [
            "php"
        ],

## Διαμόρφωση του phpmd

Για να διαμορφώσετε την επέκταση, επισκεφθείτε την
επίσημη τεκμηρίωση.
Η επέκταση δεν απαιτεί πρόσθετη διαμόρφωση.

Αυτό είναι ένα δείγμα διαμόρφωσης της επέκτασης:

        "phpmd.command": "php /home/YOUR-USER/.../phpmd/phpmd.phar",
        "phpmd.rules": "/home/YOUR-USER/.../phpmd-rulesets/phpmd_config.xml",

## Διαμόρφωση του EditorConfig για το VS Code

Το EditorConfig είναι μια μορφή αρχείου και μια συλλογή προσθέτων επεξεργαστών κειμένου για
τη διατήρηση συνεπών στυλ κώδικα μεταξύ διαφορετικών επεξεργαστών και IDE.

Για να διαμορφώσετε τον επεξεργαστή σύμφωνα με τις προτιμήσεις σας, δημιουργήστε ένα αρχείο
.editorconfig:

    ; Το EditorConfig βοηθά τους προγραμματιστές να ορίζουν και να διατηρούν συνεπή
    ; στυλ κώδικα μεταξύ διαφορετικών επεξεργαστών και IDE.

    ; Για περισσότερες πληροφορίες επισκεφθείτε το http://editorconfig.org.
    root = true

    ; Επιλέξτε μεταξύ lf ή rf για την ιδιότητα "end_of_line"
    [*]
    charset = utf-8
    end_of_line = lf
    indent_size = 2
    indent_style = space
    insert_final_newline = true
    trim_trailing_whitespace = true

    # Το editorconfig-tools δεν μπορεί να αγνοήσει μεγάλες συμβολοσειρές ή διευθύνσεις URL
    max_line_length = null

    [*.html]
    indent_style = tab

    # PSR-2
    # [*.php]
    # indent_size = 4
    # indent_style = space

    # Πρότυπα Κώδικα Joomla!
    [*.php]
    indent_size = 4
    indent_style = tab

    [*.md]
    trim_trailing_whitespace = false

    [*.yml]
    indent_style = space
    indent_size = 2

*Μεταφράστηκε από το openai.com*