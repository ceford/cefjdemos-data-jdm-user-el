<!--
{
    "source": "https://docs.joomla.org/category-list-override.md",
    "title": "\u03a0\u03b1\u03c1\u03ac\u03ba\u03b1\u03bc\u03c8\u03b7 \u03bb\u03af\u03c3\u03c4\u03b1\u03c2 \u03ba\u03b1\u03c4\u03b7\u03b3\u03bf\u03c1\u03af\u03b1\u03c2",
    "description": "\u039c\u03ac\u03b8\u03b5\u03c4\u03b5 \u03c0\u03ce\u03c2 \u03bd\u03b1 \u03b4\u03b7\u03bc\u03b9\u03bf\u03c5\u03c1\u03b3\u03ae\u03c3\u03b5\u03c4\u03b5 \u03bc\u03b9\u03b1 \u03c0\u03b1\u03c1\u03ac\u03ba\u03b1\u03bc\u03c8\u03b7 \u03c0\u03c1\u03bf\u03c4\u03cd\u03c0\u03bf\u03c5 \u03b3\u03b9\u03b1 \u03bd\u03b1 \u03b2\u03b5\u03bb\u03c4\u03b9\u03ce\u03c3\u03b5\u03c4\u03b5 \u03c4\u03b7 \u03b4\u03b9\u03ac\u03c4\u03b1\u03be\u03b7 \u03bc\u03b9\u03b1\u03c2 \u03bb\u03af\u03c3\u03c4\u03b1\u03c2 \u03b5\u03c0\u03b1\u03c6\u03ce\u03bd \u03c3\u03b5 \u03bc\u03b9\u03b1 \u03ba\u03b1\u03c4\u03b7\u03b3\u03bf\u03c1\u03af\u03b1 ",
    "author": ""
}
-->

## Η λίστα επαφών σε μια κατηγορία

Η προεπιλεγμένη διάταξη των επαφών σε μια κατηγορία ελέγχεται από ένα πρότυπο στον
κώδικα του στοιχείου com_contacts. Η προεπιλεγμένη διάταξη έχει ως εξής:

![επιτροπή πολιτισμού με χρήση της προεπιλεγμένης διάταξης και μορφοποίησης](../../../en/images/contacts/category-list-override/01-contacts-culture-committee.png)

Μπορεί να είναι προσωπική άποψη, αλλά για εμένα η προεπιλεγμένη διάταξη των επαφών δεν είναι
ιδιαίτερα ικανοποιητική. Τα προβλήματά μου:

* Οι αρχικές εικόνες πορτρέτων είχαν πλάτος 500 pixel και ήταν υπερβολικά κυρίαρχες.
* Το όνομα της επαφής δεν τονίζεται επαρκώς.
* Η λίστα με κουκκίδες των προσωπικών στοιχείων δεν έχει επικεφαλίδα και φαίνεται απομονωμένη.
* Ο ρόλος του ατόμου δεν έχει επικεφαλίδα.
* Τα πεδία της διεύθυνσης και του ταχυδρομικού κώδικα απουσιάζουν.
* Τα δεδομένα τοποθεσίας είναι ελλιπή.
* Τα δεδομένα κάθε επαφής είναι τοποθετημένα σε έναν πίνακα και είναι αρκετά στριμωγμένα σε στενές οθόνες.

Πώς, λοιπόν, μπορώ να το διορθώσω σύμφωνα με τις προτιμήσεις μου; Η λύση μου είναι να δημιουργήσω μια παράκαμψη προτύπου
και να προσθέσω ορισμένες προσαρμοσμένες μορφοποιήσεις. Αυτό είναι το αποτέλεσμα:

![επιχειρηματική επιτροπή με χρήση παράκαμψης προτύπου και προσαρμοσμένων μορφοποιήσεων](../../../en/images/contacts/category-list-override/02-contacts-business-committee.png)

## Παράκαμψη διάταξης προτύπου

Ο φάκελος com_contact/tmpl/category περιέχει τρία αρχεία PHP: default.php,
default_children.php και default_items.php. Το τελευταίο στη λίστα περιέχει τη διάταξη πίνακα
για τη λίστα.

Τα αρχεία παράκαμψης δημιουργούνται μέσω των επιλογών Σύστημα / Πρότυπα ιστοτόπου / Cassiopeia
Λεπτομέρειες και αρχεία / Δημιουργία παρακάμψεων. Επιλέξτε com_contact και, στη συνέχεια, category.
Ο φάκελος html περιέχει πλέον το com_contact/category με τα τρία αρχεία προτύπου
που αναφέρθηκαν παραπάνω. 

### Αλλαγή του αρχείου default.php σε mydefault.php

Το αρχείο `default.php` περιέχει μια γραμμή που καθορίζει ποια διάταξη θα χρησιμοποιηθεί για
κάθε μεμονωμένη εγγραφή. Επιλέξτε αυτό το αρχείο για επεξεργασία και **μετονομάστε** το σε
`mydefault.php` (ή χρησιμοποιήστε οποιοδήποτε πρόθεμα θέλετε αντί για `my`). Μην χρησιμοποιήσετε
κάτω παύλα στο όνομα αρχείου!

Όταν αργότερα μεταβείτε στη φόρμα Επαφές / Κατηγορία / Επεξεργασία, το πεδίο Διάταξη
στην καρτέλα Επιλογές σάς επιτρέπει να επιλέξετε μεταξύ της διάταξης του στοιχείου και της διάταξης
παράκαμψης. Εμφανίζεται ως εξής:

```
---From Global Options---
  Use Global
---From Component---
  Default
---From cassiopeia Template---
  mydefault

```

### Επεξεργασία του αρχείου mydefault.php

Η γραμμή 20 του `mydefault.php` περιέχει το `$this->subtemplatename = 'items';`.
Αλλάξτε το `items` σε `myitems`, ώστε οι γραμμές 18 έως 23 να είναι οι εξής:

```html
<div class="com-contact-category">
    <?php
        $this->subtemplatename = 'myitems';
        echo LayoutHelper::render('joomla.content.category_default', $this);
    ?>
</div>
```

### Αλλαγή του αρχείου default_items.php σε mydefault_myitems.php

Το αρχείο `default_items.php` περιέχει τη διάταξη για κάθε επαφή. Πρέπει να
μετονομαστεί, ώστε να διατηρηθεί η δυνατότητα χρήσης της αρχικής διάταξης. Το πρώτο μέρος του
ονόματος δεν έχει σημασία. Είναι το τμήμα `myitems` που αναφέρεται στο αρχείο
`mydefault.php` και χρησιμοποιείται για τη διάταξη.

### Επεξεργασία του αρχείου mydefault_myitems.php

Η ενότητα `<table>...</table>` αυτού του αρχείου εκτείνεται από τις γραμμές 85 έως 204. Για την
παράκαμψη διάταξης αντικατέστησα τη σήμανση πίνακα με την ακόλουθη σήμανση πλέγματος Bootstrap. Σε στενές οθόνες οι τρεις
στήλες τοποθετούνται η μία κάτω από την άλλη. Σε οθόνες με πλάτος μεγαλύτερο από
768 pixel οι στήλες εμφανίζονται η μία δίπλα στην άλλη. Η αναθεωρημένη σήμανση έχει μετακινήσει τα
προσαρμοσμένα πεδία κάτω από το όνομα της επαφής.

```
<div class="container-fluid text-center border border-2">
<?php $nrows = 0; foreach ($this->items as $i => $item) : ?>
    <?php if ($item->published !== 1 ||
        (!empty($item->publish_up) && strtotime($item->publish_up) > strtotime(Factory::getDate())) ||
        (!empty($item->publish_down) && strtotime($item->publish_down) < strtotime(Factory::getDate()))) { continue; } ?>
        <div class="row cat-list-row<?php echo $nrows % 2; $nrows += 1; ?> align-items-center">
            <div class="col-12 col-md-3">
                <?php if ($this->params->get('show_image_heading')) : ?>
                    <?php if ($item->image) : ?>
                        <?php echo LayoutHelper::render(
                            'joomla.html.image',
                            [
                                'src'   => $item->image,
                                'alt'   => 'official image of ' . $item->name,
                                'class' => 'contact-thumbnail img-thumbnail',
                            ]
                        ); ?>
                    <?php endif; ?>
                <?php endif; ?>
            </div>
            <div class="col-12 col-md-3">
                <div class="parliament-committee-fields">
                <a href="<?php echo Route::_(RouteHelper::getContactRoute($item->slug, $item->catid, $item->language)); ?>">
                    <span class="fs-2"><?php echo $this->escape($item->name); ?></span>
                </a>
                    <?php echo $item->event->beforeDisplayContent; ?>
                </div>
            </div>
            <div class="col-12 col-md-6 text-start">
                <?php if ($this->params->get('show_position_headings') && !empty($item->con_position)) : ?>
                    <strong><?php echo Text::_('COM_CONTACT_FIELD_INFORMATION_POSITION_LABEL'); ?></strong><br>
                    <?php echo $item->con_position; ?><br>
                <?php endif; ?>
                <?php if ($this->params->get('show_suburb_headings')) : ?>
                    <?php $location = []; ?>
                    <?php if (!empty($item->address)) : ?>
                        <?php $location[] = $item->address; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->suburb)) : ?>
                        <?php $location[] = $item->suburb; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->state)) : ?>
                        <?php $location[] = $item->state; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->postcode)) : ?>
                        <?php $location[] = $item->postcode; ?>
                    <?php endif; ?>
                        <strong><?php echo Text::_('COM_CONTACT_FIELD_INFORMATION_ADDRESS_LABEL'); ?></strong><br>
                    <?php echo implode("<br>\n", $location); ?><br>
                <?php endif; ?>
                <?php if (!empty($item->misc)) : ?>
                    <?php echo $item->misc; ?>
                <?php endif; ?>
            </div>
        </div>
    <?php endforeach; ?>
</div>
```

## Μορφοποίηση

Οι κλάσεις μορφοποίησης του Bootstrap μπορούν να οριστούν στο αρχείο `mydefault_myitems.php`.
Για παράδειγμα, το `<span class="fs-2">...</span>` χρησιμοποιείται για την αύξηση του μεγέθους γραμματοσειράς του ονόματος της επαφής. Άλλες μορφοποιήσεις μπορούν να προστεθούν στο αρχείο `user.css`, για
παράδειγμα, η προσαρμογή των λιστών με κουκκίδες ώστε να εμφανίζονται μόνο μέσα σε μια ετικέτα
που έχει κλάση `contactList`.

Ακολουθούν οι μορφοποιήσεις που καταχωρίστηκαν στο αρχείο user.css για να επιτευχθεί η διάταξη
της Επιχειρηματικής Επιτροπής που απεικονίζεται παραπάνω.

```
.contact-thumbnail {
  max-width: 200px;
  margin-right: 1rem;
}
a:has(.contact-thumbnail) {
  font-weight: 700;
  font-size: larger;
}
#contactList ul {
  list-style-type: none;
  padding-left: 0;
}
.cat-list-row0 {
  background-color: #efefef;
}
.cat-list-row0:hover, .cat-list-row1:hover  {
  background-color: #ddd;
}
div.parliament-committee-fields {
  text-align: left;
  margin-top: 1rem;
}
div.parliament-committee-fields ul.fields-container {
  list-style-type: none;
  padding-left: 0;
}
div.parliament-committee-fields ul.fields-container span.field-label {
  font-weight: 700;
}
```

*Μεταφράστηκε από το openai.com*