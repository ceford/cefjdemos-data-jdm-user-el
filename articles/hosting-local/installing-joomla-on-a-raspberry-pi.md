<!--
{
    "source": "https://docs.joomla.org/Installing_Joomla_on_a_Raspberry_Pi",
    "title": "\u0395\u03b3\u03ba\u03b1\u03c4\u03ac\u03c3\u03c4\u03b1\u03c3\u03b7 Raspberry Pi",
    "description": " ",
    "author": ""
}
-->

## Πρόλογος

**Σημείωση: Αυτό το έγγραφο δεν είναι ακόμη ολοκληρωμένο και πλήρως δοκιμασμένο.**

Το <a href="https://www.raspberrypi.org/"
rel="nofollow noreferrer noopener">Raspberry Pi</a> είναι ένας
μικρός υπολογιστής μίας πλακέτας, ο οποίος αναπτύχθηκε αρχικά για την
προώθηση της διδασκαλίας βασικών αρχών της επιστήμης των υπολογιστών σε
σχολεία και αναπτυσσόμενες χώρες. Λόγω της ευελιξίας του έχει γίνει πολύ
δημοφιλής και χρησιμοποιείται ως συσκευή αναπαραγωγής πολυμέσων, μικρός
αυτόνομος διακομιστής κ.λπ. Μπορείτε να το χρησιμοποιήσετε ως διακομιστή
ιστού και να εγκαταστήσετε το Joomla! σε αυτό. Αυτή η σελίδα σάς δείχνει
πώς να θέσετε σε λειτουργία τον ιστότοπό σας Joomla! στο Raspberry Pi.

## Υλικό

- **Raspberry Pi έκδοση 3 Model B** - Υπάρχουν διάφορα μοντέλα
  Raspberry Pi. Μπορείτε να χρησιμοποιήσετε τα περισσότερα μοντέλα που
  διαθέτουν θύρα Ethernet (τους τύπους Model B). Ωστόσο, για καλύτερη
  απόδοση θα χρησιμοποιήσουμε την πιο πρόσφατη έκδοση με την περισσότερη
  μνήμη RAM.
- **κάρτα micro SD** - Για το λειτουργικό σύστημα + τον διακομιστή ιστού + το Joomla.
  (Το RPi έκδοση 3 model B χρησιμοποιεί micro SD, ενώ άλλες εκδόσεις
  ενδέχεται να χρησιμοποιούν κανονικές κάρτες SD)
- **τροφοδοτικό 5 Volt (1 Amp)** - Για να τροφοδοτήσετε το Raspberry Pi θα
  χρειαστεί να μετατρέψετε την τάση του δικτύου (230V ή 110V) σε 5 Volt.
  Το Raspberry Pi χρειάζεται περίπου 1 Amp και ίσως περισσότερο αν
  συνδέσετε συσκευές USB σε αυτό.
- τυπικό **καλώδιο Ethernet** - για τη σύνδεση του RPi στο τοπικό σας
  δίκτυο / δρομολογητή / διαδίκτυο.

## Εγκατάσταση λειτουργικού συστήματος

Το λειτουργικό σύστημα Raspbian είναι μια έκδοση του Debian Linux ειδικά
μεταγλωττισμένη για το Raspberry Pi. Υπάρχουν δύο εκδόσεις του
<a href="https://www.raspberrypi.com/software/"
rel="nofollow noreferrer noopener">Raspbian</a> διαθέσιμες: **Raspbian
Jessie with Pixel Lite** (έκδοση με επιφάνεια εργασίας PIXEL βασισμένη στο
Debian Jessie) και **Raspbian Jessie Lite** (ελάχιστη έκδοση βασισμένη στο
Debian Jessie). Επειδή χρησιμοποιούμε το Raspberry Pi ως διακομιστή ιστού
για το Joomla, δεν θα χρειαστούμε το γραφικό περιβάλλον.

**Κατεβάστε** το <a href="https://www.raspberrypi.org/downloads/raspbian/"
rel="nofollow noreferrer noopener">Raspbian Jessie Lite</a> και
αποσυμπιέστε το ληφθέν αρχείο, π.χ. **2016-09-23-raspbian-jessie-lite.zip** (306
MB), σε **2016-09-23-raspbian-jessie-lite.img** (1.4 GB).

Τώρα πρέπει να αντιγράψουμε το αρχείο .img στην κάρτα (micro) SD. Μπορείτε
να χρησιμοποιήσετε ένα εργαλείο με γραφικό περιβάλλον, όπως το
<a href="https://unetbootin.github.io/"
rel="nofollow noreferrer noopener">UNetbootin</a> (για
Windows, Mac OS X και Linux), ή να το κάνετε από τη γραμμή εντολών).

**Να είστε προσεκτικοί** όταν γράφετε την εικόνα δίσκου *.img* σε άλλον
δίσκο. Αν καθορίσετε λάθος δίσκο προορισμού, θα αντικαταστήσετε τα
περιεχόμενα αυτού του δίσκου με το *.img*, καθιστώντας τον μη
χρησιμοποιήσιμο και προκαλώντας απώλεια δεδομένων.

### Windows

Σε ένα τερματικό (CMD), ελέγξτε ποια συσκευή αντιστοιχεί στην κάρτα SD και
κάντε κάτι σαν:

```
    dd bs=1M if=c:\temp\2016-09-23-raspbian-jessie-lite.img od=[the device of your SD Card]
```

Δείτε επίσης την ενότητα <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/windows.md"
rel="nofollow noreferrer noopener">Εγκατάσταση εικόνων λειτουργικού
συστήματος με χρήση των Windows</a>

### Apple OSX

Ελέγξτε ποια συσκευή χρησιμοποιείται για την κάρτα SD. Στην περίπτωσή μας
είναι η *disk1s1* και θα εκτελέσουμε στο Τερματικό:

```
    sudo dd bs=1M if=~/Downloads/2016-09-23-raspbian-jessie-lite.img of=/dev/disk1s1
```

Δείτε επίσης: <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/mac.md"
rel="nofollow noreferrer noopener">Εγκατάσταση εικόνων λειτουργικού
συστήματος σε MacOS</a>

### Linux

Συνδέουμε μια συσκευή ανάγνωσης καρτών SD με την κάρτα (micro) SD σε έναν
υπολογιστή. Με το *dmesg* μπορούμε να βρούμε το όνομα της συσκευής της
κάρτας SD. Στην περίπτωσή μας, το dmesg εμφανίζει κάτι σαν
`[xxxxxx.xxxxxxx]  sdd: sdd1 sdd2`, που σημαίνει ότι έχουμε μια κάρτα
SD με 2 διαμερίσματα. Μην γράψετε την εικόνα Raspbian σε ένα διαμέρισμα,
αλλά σε ολόκληρο τον δίσκο **sdd**.

Θα χρησιμοποιήσουμε το *dd* ("Απόρριψη δίσκου") για να γράψουμε ένα
Αρχείο εισόδου (*if*) σε ένα Αρχείο εξόδου (*of*) χρησιμοποιώντας ένα
καθορισμένο μέγεθος μπλοκ (*bs*).

**Να είστε προσεκτικοί**: Το *dd* θα γράψει σε μια συσκευή χωρίς καμία
προειδοποίηση. Ελέγξτε ξανά ότι γράφετε στη σωστή συσκευή! Αν γράψετε
στον λάθος δίσκο, θα θυμάστε για πάντα την εντολή *dd* ως
"Καταστροφέας δίσκων".

```bash
    sudo dd if=~/Downloads/2016-09-23-raspbian-jessie-lite.img of=/dev/sdd bs=4M
```

Δείτε επίσης την ενότητα <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/linux.md"
rel="nofollow noreferrer noopener">Εγκατάσταση εικόνων λειτουργικού
συστήματος σε Linux</a>

**ΠΡΟΕΙΔΟΠΟΙΗΣΗ για την έκδοση Raspbian Stretch** : Για να λειτουργεί
ένας διακομιστής SSH κατά την εκκίνηση, πρέπει να δημιουργήσετε ένα κενό
αρχείο *ssh* στο ριζικό διαμέρισμα.

## Σύνδεση του Raspberry Pi σε LAN

Όταν έχουμε εγκαταστήσει το λειτουργικό σύστημα Raspbian στην κάρτα SD,
θα:

- Τοποθετήσουμε την κάρτα micro SD στην υποδοχή κάρτας SD του Raspberry Pi.
- Συνδέσουμε ένα καλώδιο Ethernet στο Raspberry Pi και στο τοπικό
  δίκτυο (θα το συνδέσουμε στον δρομολογητή μας).
- Συνδέσουμε το τροφοδοτικό 5V στο Raspberry Pi.

Η εκκίνηση του Raspberry Pi διαρκεί περίπου 30 δευτερόλεπτα. Πρέπει να
βρούμε τη διεύθυνση IP για να συνδεθούμε σε αυτό χρησιμοποιώντας SSH.
Μπορούμε να χρησιμοποιήσουμε διαφορετικές προσεγγίσεις για αυτό:

- να συνδεθούμε στη διεπαφή ιστού του δρομολογητή μας και να αναζητήσουμε
  τις συνδεδεμένες συσκευές·
- να χρησιμοποιήσουμε ένα κινητό τηλέφωνο συνδεδεμένο στον δρομολογητή
  Wi-Fi, χρησιμοποιώντας μια εφαρμογή σάρωσης δικτύου που ονομάζεται
  **Fing Overlook**·
- να χρησιμοποιήσουμε μια εντολή όπως η **nmap**. Υποθέτοντας ότι ο
  υπολογιστής μας έχει τη διεύθυνση IP **192.168.0**.25, μπορούμε να
  βρούμε όλες τις άλλες συσκευές στο ίδιο εύρος δικτύου εκτελώντας τα
  παρακάτω:
```
    sudo nmap -sP 192.168.0/24
```

Κάτι που μπορεί να εμφανίσει τις ακόλουθες λεπτομέρειες:

    Starting Nmap 6.47 ( http://nmap.org ) at 2016-10-22 17:42 CEST
    Nmap scan report for 192.168.0.35
    Host is up (0.00042s latency).
    MAC Address: 42:42:42:42:42:42 (Raspberry Pi Foundation)

Για να συνδεθούμε στο Raspberry Pi μας, θα χρησιμοποιήσουμε την εντολή
**ssh**.

```
    ssh pi@192.168.0.35
```

Την πρώτη φορά που θα συνδεθείτε σε αυτό, θα εμφανίσει κάτι σαν το εξής:

    The authenticity of host '192.168.0.35 (192.168.0.35)' can't be established.
    ECDSA key fingerprint is 42:42:42:42:42:42:42:42:42:42:42:42:42:42:42:42.
    Are you sure you want to continue connecting (yes/no)?

Θα επιλέξουμε **Ναι**

    Warning: Permanently added 192.168.0.35 (ECDSA) to the list of known hosts.
    pi@192.168.0.35's password:

και θα χρησιμοποιήσουμε τον *προεπιλεγμένο κωδικό πρόσβασης*: *raspberry*, ο οποίος,
μετά από επιτυχή σύνδεση, θα εμφανίσει:

    The programs included with the Debian GNU/Linux system are free software;
    the exact distribution terms for each program are described in the
    individual files in /usr/share/doc/*/copyright.

    Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
    permitted by applicable law.
    pi@raspberrypi:~ $

Μπορούμε να διαμορφώσουμε το Raspberry Pi χρησιμοποιώντας μια διεπαφή
κειμένου μέσω:

    sudo raspi-config

### Εργαλείο διαμόρφωσης λογισμικού Raspberry Pi (raspi-config)

Με αυτό το εργαλείο διαμόρφωσης θα αλλάξουμε μόνο τις ακόλουθες ρυθμίσεις.

#### 1 Επέκταση συστήματος αρχείων

Από προεπιλογή, ο χώρος στον δίσκο της κάρτας SD έχει το ίδιο μέγεθος με
το αρχείο .img των 1,4 GB που χρησιμοποιήσατε για να δημιουργήσετε την
κάρτα SD για το Raspberry Pi. Μπορείτε να χρησιμοποιήσετε αυτή την επιλογή
για να αξιοποιήσετε τον υπόλοιπο χώρο στον δίσκο.

#### 2 Αλλαγή κωδικού πρόσβασης χρήστη

Για λόγους ασφαλείας είναι καλύτερο να **αλλάξετε τον προεπιλεγμένο κωδικό
πρόσβασης** "raspberry" το συντομότερο δυνατό.

#### 3 Επιλογές εκκίνησης

Θέλουμε το Raspberry Pi να εκκινεί στην Κονσόλα κειμένου

##### B2 Αυτόματη σύνδεση στην κονσόλα — Κονσόλα κειμένου, αυτόματη σύνδεση ως χρήστης 'pi'

#### 9 Προηγμένες επιλογές

##### A3 Κατανομή μνήμης

Επειδή θα χρησιμοποιήσουμε το Raspberry Pi ως διακομιστή χωρίς οθόνη,
χωρίς να το συνδέσουμε σε οθόνη, μπορούμε να μειώσουμε τη μνήμη που
χρησιμοποιείται για την GPU από 64 σε **16**

#### 5 Επιλογές διεθνοποίησης

##### I2 Αλλαγή ζώνης ώρας

Θα αλλάξουμε τη ζώνη ώρας στη δική μας ζώνη ώρας (π.χ. Europe/Amsterdam)

Μετά από όλες τις αλλαγές θα κάνουμε επανεκκίνηση του Raspberry Pi και
θα συνδεθούμε ξανά με τον νέο μας κωδικό πρόσβασης.

    ssh pi@192.168.0.35

Τώρα είναι ώρα να εγκαταστήσουμε όλα τα υπόλοιπα.

## Ενημέρωση λογισμικού

Πριν εγκαταστήσουμε οτιδήποτε άλλο, θα:

- **ενημερώσουμε** τη λίστα των εκδόσεων λογισμικού από όλα τα εξωτερικά
  αποθετήρια
    sudo apt-get update

- **αναβαθμίσουμε** όλο το εγκατεστημένο λογισμικό
    sudo apt-get upgrade

**Η ενημέρωση της λίστας εκδόσεων και η αναβάθμιση όλου του λογισμικού είναι
κάτι που πρέπει να γίνεται τακτικά.**

## Διακομιστής ιστού Nginx

Μια γρήγορη και ελαφριά εναλλακτική λύση στον διακομιστή ιστού Apache είναι
ο ολοένα και πιο δημοφιλής διακομιστής ιστού **Nginx**.

### Εγκατάσταση του Nginx

Θα εγκαταστήσουμε το nginx και όλες τις εξαρτήσεις (δηλαδή: το λογισμικό
που χρειάζεται το nginx για να λειτουργήσει) με

    sudo apt-get install nginx

Θα λάβουμε ένα μήνυμα όπως:

    Reading package lists... Done
    Building dependency tree
    Reading state information... Done
    The following extra packages will be installed:
     fontconfig-config fonts-dejavu-core libfontconfig1 libgd3 libjbig0 libtiff5 libvpx1 libxpm4 libxslt1.1 nginx-common nginx-full
    Suggested packages:
     libgd-tools fcgiwrap nginx-doc ssl-cert
    The following NEW packages will be installed:
     fontconfig-config fonts-dejavu-core libfontconfig1 libgd3 libjbig0 libtiff5 libvpx1 libxpm4 libxslt1.1 nginx nginx-common nginx-full
    0 upgraded, 12 newly installed, 0 to remove and 0 not upgraded.
    Need to get 3,550 kB of archives.
    After this operation, 8,666 kB of additional disk space will be used.
    Do you want to continue? [Y/n] y

Επιλέγοντας "y", θα εγκατασταθούν το nginx και όλα τα απαραίτητα πακέτα.

Μπορείτε να ελέγξετε την εγκατάσταση με ένα πρόγραμμα περιήγησης. Μεταβείτε
στη διεύθυνση IP του Raspberry Pi σας, στη δική μας περίπτωση
<a href="http://192.168.0.35/"
rel="nofollow noreferrer noopener">http://192.168.0.35/</a>. Θα πρέπει να
δούμε ένα μήνυμα όπως:

    Welcome to nginx on Debian!
    If you see this page, the nginx web server is successfully installed and working on Debian. Further configuration is required.
    For online documentation and support please refer to nginx.org
    Please use the reportbug tool to report bugs in the nginx package with Debian.
    However, check existing bug reports before reporting a  new bug.
    Thank you for using debian and nginx.

#### Εκκίνηση και διακοπή του Nginx

Μετά την εγκατάσταση, το Nginx θα εκκινηθεί αυτόματα. Μπορείτε να:

- Διακόψετε το Nginx: sudo service nginx stop
- Εκκινήσετε το Nginx: sudo service nginx start
- Επανεκκινήσετε το Nginx: sudo service nginx restart

### Ρύθμιση του Nginx

#### Καθολική ρύθμιση του Nginx

Στην καθολική ρύθμιση του Nginx μπορούμε να διαμορφώσουμε την
προεπιλεγμένη προσωρινή αποθήκευση κ.λπ. Το Raspberry Pi 3 χρησιμοποιεί
επεξεργαστή ARM Cortex-A53 1,2 GHz 64-bit **τετραπλού πυρήνα**. Αν έχετε
παλαιότερη έκδοση με λιγότερους πυρήνες CPU, τότε θα πρέπει να χρησιμοποιήσετε

    sudo nano /etc/nginx/nginx.conf

για να αλλάξετε το "worker_processes", ώστε να αντιστοιχεί στον αριθμό των CPU
της συσκευής σας. Από προεπιλογή έχει ρυθμιστεί ως εξής:

    worker_processes 4;

οπότε για το Raspberry Pi 3 δεν χρειάζεται να το αλλάξετε.

Μετά την αλλαγή της ρύθμισης του Nginx ή της ρύθμισης του εικονικού
τομέα, πρέπει να εκτελέσετε την εντολή

    sudo nginx reload

για να εφαρμοστούν οι αλλαγές.

#### Εικονικοί τομείς

Είναι δυνατή η εκτέλεση πολλών ιστότοπων Joomla στον ίδιο διακομιστή με τη χρήση
εικονικών τομέων.

Τοποθετήστε κάθε ιστότοπο σε ξεχωριστό φάκελο στην προεπιλεγμένη ρίζα ιστού /var/www/,
για παράδειγμα:

- /var/www/example.com/
- /var/www/voorbeeld.nl/
    sudo mkdir /var/www/example.com
    sudo mkdir /var/www/voorbeeld.nl

Για κάθε ιστότοπο θα δημιουργήσουμε έναν εικονικό τομέα, ο οποίος είναι ουσιαστικά
ένα αρχείο κειμένου με πληροφορίες ειδικές για τον τομέα:

- /etc/nginx/sites-available/example.com
    server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/example.com;

    access_log /var/log/nginx/example.com.access_log;
    error_log /var/log/nginx/example.com.error_log info;

    location / {
      index index.php index.html index.htm;
      }
    }

- /etc/nginx/sites-available/voorbeeld.nl
    server {
    listen 80;
    server_name voorbeeld.nl www.voorbeeld.nl;
    root /var/www/voorbeeld.nl;

    access_log /var/log/nginx/voorbeeld.nl.access_log;
    error_log /var/log/nginx/voorbeeld.nl.error_log info;

    location / {
      index index.php index.html index.htm;
      }
    }

Πρέπει να ενεργοποιήσουμε κάθε ιστότοπο δημιουργώντας έναν σύνδεσμο από το /etc/nginx/sites-enabled/
προς τον εικονικό τομέα στο "sites-available". Δημιουργούμε έναν συμβολικό σύνδεσμο
για κάθε εικονικό τομέα:

    sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/example.com
    sudo ln -s /etc/nginx/sites-available/voorbeeld.nl /etc/nginx/sites-enabled/voorbeeld.nl

Για να εφαρμοστεί αυτή η ρύθμιση εικονικού τομέα, εκτελούμε

    sudo nginx reload

και, όταν όλα έχουν ρυθμιστεί σωστά, θα εμφανιστεί:

    Reloading nginx configuration: nginx.

## Βάση δεδομένων

Μπορούμε να εγκαταστήσουμε τη MariaDB ή το MySQL· το Joomla θα λειτουργήσει και με τα δύο. Ας
εγκαταστήσουμε τη MariaDB με:

    sudo apt-get install mariadb-server

Κατά την εγκατάσταση πρέπει να προσθέσετε έναν κωδικό πρόσβασης για τον χρήστη **root**.
Ας δημιουργήσουμε έναν **κωδικό πρόσβασης βάσης δεδομένων**, για παράδειγμα
**correcthorsebatterystaple**.

Τέλος, ας βελτιώσουμε την ασφάλεια της εγκατάστασης MariaDB
καταργώντας λογαριασμούς root που είναι προσβάσιμοι εκτός του τοπικού υπολογιστή,
λογαριασμούς ανώνυμων χρηστών και τη δοκιμαστική βάση δεδομένων. Μπορούμε να το κάνουμε με

    mysql_secure_installation

## PHP

Για την PHP θα εγκαταστήσουμε το **php-fpm** (FastCGI Process Manager), το οποίο
εκτελείται ως δαίμονας και δέχεται αιτήματα Fast/CGI. Επιπλέον, θα
εγκαταστήσουμε το **php5-mysql**, το οποίο είναι μια λειτουργική μονάδα για
συνδέσεις με βάσεις δεδομένων MySQL απευθείας από σενάρια PHP.

η νεότερη php7 πρέπει να εγκατασταθεί με

    sudo apt-get install php-fpm php-mysql

Τώρα πρέπει να ενημερώσουμε το Nginx ότι πρέπει να χρησιμοποιεί το php-fpm για αρχεία .php.
Προσθέτουμε μερικές γραμμές στους εικονικούς τομείς μας:

    sudo nano /etc/nginx/sites-available/example.com

προσθέστε:

    location ~ \.php$ {
    fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
    fastcgi_index index.php;
    include fastcgi_params;
    }

Δοκιμάστε το δημιουργώντας το ακόλουθο αρχείο PHP

    sudo nano /var/www/example.com/test.php

Χρησιμοποιούμε ένα πρόγραμμα περιήγησης για να ελέγξουμε αν βλέπουμε τη σελίδα διαμόρφωσης της PHP στη διεύθυνση
<a href="http://192.168.0.35/example.com/test.php"
rel="nofollow noreferrer noopener">http://192.168.0.35/example.com/test.php</a>

## Joomla!

- προς υλοποίηση
```
    sudo wget https://github.com/joomla/joomla-cms/releases/download/3.6.3/Joomla_3.6.3-Stable-Full_Package.zip
    sudo unzip -x Joomla_3.6.3-Stable-Full_Package.zip
```

## Σύνδεση του Raspberry Pi στο Internet

Θέλουμε οι χρήστες στο Internet να μπορούν να επισκέπτονται τον ιστότοπό μας Joomla στο
Raspberry Pi. Για να το πετύχουμε αυτό, πρέπει να **διαμορφώσουμε τον
δρομολογητή Internet** ώστε να προωθεί όλη την **εισερχόμενη κίνηση** στη θύρα 80 **προς
το Raspberry Pi**.

Χρησιμοποιήστε το πρόγραμμα περιήγησης στο Web για να συνδεθείτε στη διεπαφή Web του δρομολογητή σας. Ένας
δρομολογητής βρίσκεται συνήθως στον πρώτο αριθμό της περιοχής IP σας, στη
δική μας περίπτωση στη διεύθυνση 192.168.0.1. Στον δρομολογητή μας διαμορφώνουμε την **Προώθηση θυρών**:

- Εξωτερική διεύθυνση IP: 0.0.0.0
- Εξωτερική αρχική θύρα: 80
- Εξωτερική τελική θύρα: 80
- Εσωτερική διεύθυνση IP: 192.168.0.35 ( = το Raspberry Pi μας)
- Εσωτερική αρχική θύρα: 80
- Εσωτερική τελική θύρα: 80
- Πρωτόκολλο: TCP

Βεβαιωθείτε ότι είναι ενεργοποιημένη.

Αν όλα λειτουργούν σωστά, τότε θα πρέπει να βλέπετε τον δικό σας ιστότοπο Joomla
στο Raspberry Pi επισκεπτόμενοι την εξωτερική σας διεύθυνση IP (Βρείτε
την εξωτερική σας διεύθυνση IP με ένα εργαλείο όπως το
<a href="http://www.whatsmyip.org/"
rel="nofollow noreferrer noopener">whatsmyip.org</a>).

### Χρήση ονόματος τομέα

Ας υποθέσουμε ότι η εξωτερική μας διεύθυνση IP είναι 42.42.42.42. Ας υποθέσουμε επίσης
ότι έχουμε καταχωρίσει ένα όνομα τομέα με την ονομασία example.com. Θα
θέλαμε να διαθέσουμε τον ιστότοπό μας Joomla στο Raspberry Pi στους επισκέπτες
που επισκέπτονται το example.com. Αν ο καταχωρητής του ονόματος τομέα σας μάς παρέχει τη
δυνατότητα να διαμορφώσουμε τον διακομιστή **Συστήματος ονομάτων τομέα (DNS)**,
τότε θα χρειαστεί να δημιουργήσουμε μια **εγγραφή MX** στο DNS, η οποία θα δείχνει το
**όνομα τομέα μας προς** τη **διεύθυνση IP** μας 42.42.42.42. Σημειώστε ότι μπορεί να χρειαστούν
έως και 24 ώρες μέχρι όλοι οι πάροχοι Internet να ανακατευθύνουν την κίνηση των
πελατών τους στην ρυθμισμένη εγγραφή MX.

### Στατική διεύθυνση IP

Οι περισσότεροι δρομολογητές θα συνεχίσουν να εκχωρούν την ίδια εσωτερική διεύθυνση IP στο
Raspberry Pi σας. Μερικές φορές είναι καλύτερο να διαμορφώσετε το Raspberry Pi σας ώστε
να χρησιμοποιεί στατική διεύθυνση IP:

    sudo nano /etc/network/interfaces

αλλάξτε το

    iface eth0 inet static

σε

    iface eth0 inet static
    address 192.168.0.35
    netmask 255.255.255.0
    gateway 192.168.0.1

Η πύλη είναι η διεύθυνση IP του δρομολογητή σας. Μπορείτε επίσης να τη βρείτε χρησιμοποιώντας την εντολή

    route

# Εξωτερικοί σύνδεσμοι

- <a href="https://raspberrypi.org"
  rel="nofollow noreferrer noopener">Raspberry Pi Foundation</a> (RPF) -
  επίσημος ιστότοπος και φόρουμ
- <a href="http://elinux.org/RaspberryPiBoard"
rel="nofollow noreferrer noopener">Raspberry Pi Wiki</a>,
  με την υποστήριξη του RPF
- Βίντεο της παρουσίασης
  <a href="https://youtu.be/u2MFQCoexD0"
  rel="nofollow noreferrer noopener">Joomla on Raspberry
  Pi (with Nginx)</a> στο Joomladay Germany 2013 στη Νυρεμβέργη της Γερμανίας

*Μεταφράστηκε από το openai.com*