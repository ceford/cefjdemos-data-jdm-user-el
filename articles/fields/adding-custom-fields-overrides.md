<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "\u03a0\u03b1\u03c1\u03ac\u03b4\u03b5\u03b9\u03b3\u03bc\u03b1 \u03c0\u03b1\u03c1\u03ac\u03ba\u03b1\u03bc\u03c8\u03b7\u03c2 \u03c0\u03c1\u03bf\u03c4\u03cd\u03c0\u03bf\u03c5",
    "description": " ",
    "author": ""
}
-->

## Αυτόματη εμφάνιση πεδίου

Κάθε ένα από τα διαθέσιμα πεδία διαθέτει μια επιλογή με την ονομασία *Αυτόματη εμφάνιση*, η οποία
μπορεί να οριστεί σε μία από τις ακόλουθες επιλογές:

* Μετά τον τίτλο
* Πριν από το περιεχόμενο εμφάνισης
* Μετά το περιεχόμενο εμφάνισης
* Να μην εμφανίζεται αυτόματα

Εάν επιλεγεί το τελευταίο από αυτά τα στοιχεία, το πεδίο δεν εμφανίζεται εκτός εάν
δημιουργήσετε μια παράκαμψη προτύπου για να διαχειριστείτε μόνοι σας την εμφάνισή του. Εναλλακτικά, μπορείτε να προσθέσετε
το `{field ID}` σε ένα άρθρο για να τοποθετήσετε το πεδίο όπου θέλετε. Ωστόσο,
θα πρέπει να θυμάστε να το κάνετε αυτό σε κάθε άρθρο.

Αυτό το παράδειγμα δείχνει πώς να δημιουργήσετε μια παράκαμψη προτύπου για μια επαφή. Οι
μέθοδοι ισχύουν επίσης για τα στοιχεία Περιεχομένου και Χρήστη.

## Δημιουργία παράκαμψης προτύπου

Από το μενού διαχειριστή:

* Επιλέξτε **Σύστημα / Πρότυπα ιστότοπου / Cassiopeia — Λεπτομέρειες και αρχεία**
* Επιλέξτε την καρτέλα **Δημιουργία παρακάμψεων**.
* Επιλέξτε **com_contact** από το πλαίσιο *Στοιχεία*
* Επιλέξτε **Επαφή** από τη λίστα των διαθέσιμων προβολών. Αυτή είναι η διάταξη για
μια μεμονωμένη επαφή.

Στο πλαίσιο **Επεξεργαστής**:
* Επιλέξτε **html / com_contact / contact / default.php**, το οποίο είναι το αρχείο
που ορίζει τη συνολική διάταξη της σελίδας μιας μεμονωμένης επαφής.
* Κάντε κύλιση προς τα κάτω σε αυτό το αρχείο και παρατηρήστε μια σειρά από μπλοκ `<php if (...) : ?>`.
Κάθε ένα θα εμφανίζει ή θα αποκρύπτει μια ενότητα κειμένου ανάλογα με τις ρυθμίσεις της επαφής.
* Παρατηρήστε τις γραμμές που περιέχουν
```
    <?php echo $this->item->event->afterDisplayTitle; ?> (line 73)
    <?php echo $this->item->event->beforeDisplayContent; ?> (line 98)
    <?php echo $this->item->event->afterDisplayContent; ?> (line 189)
```

Μία από αυτές τις μεταβλητές ή καμία από αυτές συμπληρώνεται, ανάλογα με την τιμή
του πεδίου Αυτόματη εμφάνιση.

## Χρήση πεδίων στην παράκαμψή σας

Έχετε πρόσβαση σε όλα τα πεδία που αντιστοιχούν στο τρέχον στοιχείο μέσω της ιδιότητας
`$this->item->jcfields`, η οποία είναι ένας πίνακας που περιέχει τα ακόλουθα
δεδομένα για κάθε πεδίο (αυτό το παράδειγμα αφορά ένα πεδίο επεξεργαστή κειμένου):

```php
    Array
    (
        [4] => stdClass Object
            (
                [id] => 4
                [title] => article-editor
                [name] => article-editor
                [checked_out] => 0
                [checked_out_time] => 0000-00-00 00:00:00
                [note] =>
                [state] => 1
                [access] => 1
                [created_time] => 2017-04-07 12:08:59
                [created_user_id] => 856
                [ordering] => 0
                [language] => *
                [fieldparams] => Joomla\Registry\Registry Object
                    (
                        [data:protected] => stdClass Object
                            (
                                [buttons] =>
                                [width] =>
                                [height] =>
                                [filter] =>
                            )

                        [initialized:protected] => 1
                        [separator] => .
                    )

                [params] => Joomla\Registry\Registry Object
                    (
                        [data:protected] => stdClass Object
                            (
                                [hint] =>
                                [render_class] =>
                                [class] =>
                                [showlabel] => 1
                                [disabled] => 0
                                [readonly] => 0
                                [show_on] =>
                                [display] => 2
                            )

                        [initialized:protected] => 1
                        [separator] => .
                    )

                [type] => editor
                [default_value] =>
                [context] => com_content.article
                [group_id] => 0
                [label] => article-editor
                [description] =>
                [required] => 0
                [language_title] =>
                [language_image] =>
                [editor] =>
                [access_level] => Public
                [author_name] => Super User
                [group_title] =>
                [group_access] =>
                [group_state] =>
                [value] => Bar
                [rawvalue] => Bar
            )
    )
```

## Απόδοση του πεδίου

Η συνάρτηση `FieldsHelper::render()` χρησιμοποιείται για την απόδοση κάθε πεδίου. Αρχικά προσθέστε μια
δήλωση `use Joomla\Component\Fields\Administrator\Helper\FieldsHelper;` στη λίστα των δηλώσεων `use` στο επάνω μέρος του αρχείου παράκαμψης:

```php
defined('_JEXEC') or die;

use Joomla\CMS\Helper\ContentHelper;
use Joomla\CMS\HTML\HTMLHelper;
use Joomla\CMS\Language\Text;
use Joomla\CMS\Layout\FileLayout;
use Joomla\CMS\Layout\LayoutHelper;
use Joomla\CMS\Plugin\PluginHelper;
use Joomla\CMS\Router\Route;
use Joomla\Component\Contact\Site\Helper\RouteHelper;
use Joomla\Component\Fields\Administrator\Helper\FieldsHelper;
```

Στη συνέχεια, οπουδήποτε θέλετε να τοποθετήσετε τα πεδία στο πρότυπό σας, χρησιμοποιήστε τον ακόλουθο
κώδικα:
```php
<?php foreach ($this->item->jcfields as $field) : ?>
    <?php echo FieldsHelper::render($field->context, 'field.render', array('field' => $field)); ?><br>
<?php endforeach ?>
```

Ή για μια ακατέργαστη παράκαμψη, η οποία δεν μεταφράζει την ετικέτα:

```php
<?php foreach ($this->item->jcfields as $field) : ?>
    <?php echo $field->label . ':' . $field->value; ?><br>
<?php endforeach ?>
```

## Φόρτωση μεμονωμένων πεδίων

Για να προσθέσετε μεμονωμένα πεδία στο περιεχόμενό σας, ξεκινήστε επιλέγοντας
συγκεκριμένα ονόματα για τα προσαρμοσμένα πεδία σας, χρησιμοποιώντας το πεδίο **Όνομα**,
το οποίο θα χρησιμοποιηθεί για την άμεση αναφορά στο πεδίο από τον κώδικα της παράκαμψης. Στην καρτέλα
`Επιλογές`, επιλέξτε **Όχι** στο πεδίο `Αυτόματη εμφάνιση`, ώστε
να αποτρέψετε την αυτόματη εμφάνισή του σε οποιαδήποτε από τις τυπικές
θέσεις.

Στη συνέχεια, για να ενεργοποιήσετε την άμεση πρόσβαση στα προσαρμοσμένα πεδία με βάση το όνομά τους σε μια παράκαμψη,
τοποθετήστε τον παρακάτω κώδικα στην αρχή του αρχείου σας. Θα πρέπει να το κάνετε αυτό
σε κάθε αρχείο παράκαμψης PHP στο οποίο θέλετε να τοποθετήσετε μεμονωμένα προσαρμοσμένα
πεδία.

```php
<?php foreach($this->item->jcfields as $jcfield) {
    $this->item->jcFields[$jcfield->name] = $jcfield;
} ?>
```

Τέλος, θα πρέπει να προσθέσετε τον κώδικα τοποθέτησης του πεδίου στο σημείο όπου θέλετε
να εμφανίζεται η ετικέτα ή η τιμή του πεδίου.

Για να προσθέσετε την **ετικέτα** του πεδίου στην παράκαμψή σας, εισαγάγετε τον κώδικα
παρακάτω, αντικαθιστώντας το `name-of-field` με το όνομα του πεδίου.

```php
<?php echo $this->item->jcFields['name-of-field']->label; ?>:&nbsp;
```

Για να προσθέσετε την **τιμή** του πεδίου στην παράκαμψή σας, εισαγάγετε τον κώδικα
παρακάτω, αντικαθιστώντας το `name-of-field` με το όνομα του πεδίου.

```php
<?php echo $this->item->jcFields['name-of-field']->rawvalue; ?>
```

Μπορείτε να προσθέσετε αυτόν τον κώδικα σε οποιοδήποτε τμήμα της παράκαμψής σας. Παραδείγματα: το
περιεχόμενο ενός div, το src σε μια ετικέτα `img`, μέσα σε ένα χαρακτηριστικό κλάσης CSS,
κ.λπ.

*Μεταφράστηκε από το openai.com*