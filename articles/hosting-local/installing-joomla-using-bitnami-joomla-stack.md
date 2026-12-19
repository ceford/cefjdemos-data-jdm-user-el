<!--
{
    "source": "https://docs.joomla.org/Installing_Joomla!_using_BitNami_Joomla!_stack",
    "title": "\u0395\u03b3\u03ba\u03b1\u03c4\u03ac\u03c3\u03c4\u03b1\u03c3\u03b7 Bitnami",
    "description": " ",
    "author": ""
}
-->

## Πρόλογος

**ΣΗΜΕΙΩΣΗ:** Η στοίβα BitNami Joomla! δεν διατίθεται πλέον ως αυτόνομο πρόγραμμα εγκατάστασης.
Αντίθετα, διατίθεται ως: 1) Μια παρουσία βασισμένη στο cloud, 2) Σε ένα κοντέινερ, είτε
Kubernetes είτε Docker, ή 3) Μια εικονική μηχανή. Η εικονική μηχανή θα εκτελείται στο
λειτουργικό σας σύστημα μέσα σε έναν hypervisor, όπως το Virtual Box ή το VMware Player.
Εξακολουθεί να περιλαμβάνει όλες τις απαιτούμενες εξαρτήσεις, όπως και το αυτόνομο πρόγραμμα εγκατάστασης.

Η Επιλογή 1 παρακάτω δεν ισχύει πλέον. Επίσης, στην Επιλογή 2, η στοίβα BitNami Lamp
παρακάτω διατίθεται στο cloud ή ως εικονική μηχανή. Σε κάθε περίπτωση, το Bitnami καθιστά
εύκολη και ολοκληρωμένη την αποδοτική τοπική εγκατάσταση του Joomla!.

Μπορείτε να κατεβάσετε την πιο πρόσφατη έκδοση του πακέτου Bitnami για το Joomla! για
Windows, Linux και Mac από τη διεύθυνση <a href="http://bitnami.org/stack/joomla"
rel="nofollow noreferrer noopener">http://bitnami.org/stack/joomla</a>.

**Απαιτείται αναθεώρηση!**

Η στοίβα BitNami Joomla! είναι ένα πρόγραμμα εγκατάστασης «όλα σε ένα», το οποίο διευκολύνει την
εγκατάσταση του Joomla στον υπολογιστή σας. Είναι δωρεάν, εύχρηστο και
αυτοτελές. Αυτό σημαίνει ότι περιλαμβάνει και ρυθμίζει αυτόματα
κάθε τμήμα λογισμικού (εξάρτηση) που είναι απαραίτητο για την εκτέλεση του Joomla για
σκοπούς ανάπτυξης ή παραγωγής, συμπεριλαμβανομένων των Apache HTTP Server, MySQL
και PHP.

## Επιλογή 1: Στοίβα Joomla! (Προτεινόμενη)

Αυτή η μέθοδος προϋποθέτει ότι έχετε ήδη εγκαταστήσει ένα
περιβάλλον (**W**indows/**L**inux/**M**ac)...**AMP**(Apache HTTP Server, MySQL, &
PHP).

### Εγκατάσταση του Joomla! Stack

Ανεξάρτητα από το λειτουργικό σύστημα που χρησιμοποιείτε (Windows / Linux /
Mac), η διαδικασία εγκατάστασης είναι η ίδια.

Κατεβάστε την πιο πρόσφατη έκδοση του Joomla! Stack από τον
<a href="http://bitnami.org/stack/joomla"
rel="nofollow noreferrer noopener">ιστότοπο της BitNami</a>.

Εντοπίστε το πρόγραμμα εγκατάστασης που μόλις κατεβάσατε (το όνομα του
αρχείου θα είναι παρόμοιο με bitnami-joomla-VERSION-linux-installer.run.
Κάντε διπλό κλικ στο εικονίδιο για να εκκινήσετε το πρόγραμμα εγκατάστασης.

Αν χρησιμοποιείτε Linux, θα πρέπει πρώτα να εκχωρήσετε δικαιώματα
εκτέλεσης στο αρχείο, χρησιμοποιώντας την ακόλουθη εντολή:

chmod +x /path/to/bitnami-joomla-VERSION-linux-installer.run

<img src="https://docs.joomla.org/images/a/a0/Joomla_welcome2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Ρύθμιση του Joomla Bitnami lampstack" />

Κάντε κλικ στο "Next".

<img src="https://docs.joomla.org/images/5/5f/Joomla_components2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Στοιχεία του Joomla Bitnami lampstack" />

Επιλέξτε τα στοιχεία που θέλετε να εγκαταστήσετε. Αν δεν είστε σίγουροι,
αφήστε επιλεγμένα τα προεπιλεγμένα στοιχεία. Κάντε κλικ στο "Next" όταν
ολοκληρώσετε.

<img src="https://docs.joomla.org/images/0/0a/Joomla_directory2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Κατάλογος εγκατάστασης του Joomla Bitnami lampstack" />

Τώρα θα σας ζητηθεί πού θέλετε να εγκαταστήσετε το πρόγραμμα. Καθορίστε
την τοποθεσία όπου θέλετε να εγκαταστήσετε το BitNami Joomla! stack και
κάντε κλικ στο "Next" όταν ολοκληρώσετε.

<img src="https://docs.joomla.org/images/3/3c/Joomla_userdata2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Λογαριασμός διαχειριστή του Joomla Bitnami lampstack" />

Το όνομα χρήστη και ο κωδικός πρόσβασης που θα ορίσετε εδώ θα
χρησιμοποιηθούν για τη δημιουργία του λογαριασμού διαχειριστή στο Joomla!
Κάντε κλικ στο "Next" όταν ολοκληρώσετε.

<img src="https://docs.joomla.org/images/8/8b/Joomla_sitename2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Όνομα ιστότοπου του Joomla Bitnami lampstack" />

Πληκτρολογήστε το όνομα που θέλετε να χρησιμοποιήσετε για τον ιστότοπό σας
Joomla και κάντε κλικ στο "Next".

<img src="https://docs.joomla.org/images/d/dd/JoomlaReadytoinstall2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Το Joomla Bitnami lampstack είναι έτοιμο για εγκατάσταση" />

Το πρόγραμμα εγκατάστασης σάς επιτρέπει να διαμορφώσετε έναν λογαριασμό
email, ώστε το Joomla! να μπορεί να στέλνει ειδοποιήσεις μέσω email. Κάντε
κλικ στο "Next".

<img src="https://docs.joomla.org/images/9/9d/JoomlaCopyingfiles2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Αντιγραφή αρχείων του Joomla Bitnami lampstack" />

Περιμένετε ένα λεπτό, ενώ το πρόγραμμα εγκατάστασης αντιγράφει τα αρχεία
και διαμορφώνει την εγκατάσταση του Joomla!.

<img src="https://docs.joomla.org/images/e/ea/Joomlafinalscreen2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Τελική οθόνη του Joomla Bitnami lampstack" />

Το Joomla! έχει πλέον εγκατασταθεί και είναι έτοιμο για χρήση. Κάντε κλικ
στο "Finish" για να εκκινήσετε την εφαρμογή.

<img src="https://docs.joomla.org/images/8/8d/JoomlaManager.png"
decoding="async" data-file-width="784" data-file-height="586"
width="784" height="586" alt="Διαχείριση διακομιστών του Joomla Bitnami lampstack" />

Η χρήση του εργαλείου διαχείρισης για την εκκίνηση/διακοπή των διακομιστών
Apache και MySQL είναι εύκολη.

<img
src="https://docs.joomla.org/images/7/73/Joomlaapplicationscreen2.png"
decoding="async" data-file-width="982" data-file-height="729"
width="982" height="729" alt="Οθόνη εφαρμογής Joomla" />

Μπορείτε εύκολα να διαχειριστείτε τη βάση δεδομένων του Joomla! με το
phpMyAdmin.

<img src="https://docs.joomla.org/images/f/f3/JoomlaphpMyAdmin.png"
decoding="async" data-file-width="982" data-file-height="751"
width="982" height="751" alt="Οθόνη phpMyAdmin" />

## Επιλογή 2: BitNami LAMPStack και Joomla!

### Τι είναι το BitNami LAMPStack;

Το BitNami LAMPStack είναι ένα δωρεάν, εύκολο στην εγκατάσταση πακέτο που
περιλαμβάνει κάθε τμήμα λογισμικού (εξάρτηση) που είναι απαραίτητο για τη
ρύθμιση ενός περιβάλλοντος LAMP (Apache, MySQL και PHP για Linux) και τη
λειτουργία του για σκοπούς ανάπτυξης ή παραγωγής. Είναι αυτόνομο, δεν
τροποποιεί το σύστημά σας και μπορεί να απεγκατασταθεί εύκολα. Μπορείτε να
κατεβάσετε την πιο πρόσφατη έκδοση του BitNami LAMPStack για Linux από τη
<a href="http://bitnami.org/stack/lampstack"
rel="nofollow noreferrer noopener">http://bitnami.org/stack/lampstack</a>.
Διατίθενται επίσης μια <a href="http://bitnami.org/stack/wampstack"
rel="nofollow noreferrer noopener">έκδοση για Windows</a>
και μια <a href="http://bitnami.org/stack/mampstack"
rel="nofollow noreferrer noopener">έκδοση για OS X</a>.

Ανεξάρτητα από το λειτουργικό σύστημα που χρησιμοποιείτε (Windows / Linux /
Mac), η διαδικασία εγκατάστασης είναι η ίδια.

### Εγκατάσταση του BitNami LAMPStack

Βρείτε το πρόγραμμα εγκατάστασης που μόλις κατεβάσατε από τον ιστότοπο
του BitNami (το όνομα αρχείου θα είναι παρόμοιο με το
bitnami-lampstack-VERSION-linux-installer.run). Κάντε διπλό κλικ στο
εικονίδιο για να εκκινήσετε το πρόγραμμα εγκατάστασης.

<img src="https://docs.joomla.org/images/1/14/Lampstack_welcome.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Καλώς ήρθατε στο Bitnami lampstack" />

Κάντε κλικ στο "Forward".

<img src="https://docs.joomla.org/images/7/78/Lampstack_directory.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Κατάλογος Bitnami lampstack" />

Τώρα θα σας ζητήσει πού θέλετε να εγκαταστήσετε το πρόγραμμα. Επιλέξτε
τη θέση στον υπολογιστή σας και κάντε κλικ στο "Forward" όταν
ολοκληρώσετε.

<img src="https://docs.joomla.org/images/2/22/Lampstack_passwd.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Κωδικός πρόσβασης Bitnami lampstack" />

Πληκτρολογήστε τον κωδικό πρόσβασης root της MySQL. Αυτός θα είναι ο
κωδικός πρόσβασης για τον χρήστη "root" της βάσης δεδομένων.

<img
src="https://docs.joomla.org/images/7/72/LampstackReadytoinstall.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Το Bitnami lampstack είναι έτοιμο για εγκατάσταση" />

Το πρόγραμμα εγκατάστασης είναι πλέον έτοιμο να ξεκινήσει τη διαδικασία
εγκατάστασης. Κάντε κλικ στο "Forward".

<img src="https://docs.joomla.org/images/1/19/LampstackCopyingfiles.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Αντιγραφή αρχείων Bitnami lampstack" />

Περιμένετε ένα λεπτό έως ότου το πρόγραμμα εγκατάστασης αντιγράψει τα
αρχεία και ρυθμίσει την εγκατάσταση του LAMPStack.

<img src="https://docs.joomla.org/images/b/bc/Lampstackfinalscreen.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Τελική οθόνη Bitnami lampstack" />

Το BitNami LAMPStack έχει πλέον ρυθμιστεί και είναι έτοιμο για χρήση.
Κάντε κλικ στο "Finish" για να εκκινήσετε την εφαρμογή.

### Μη αυτόματη εγκατάσταση του Joomla!

Ακολουθήστε τις οδηγίες που περιγράφονται στο άρθρο Εγκατάσταση του
Joomla.

*Μετάφραση από το openai.com*