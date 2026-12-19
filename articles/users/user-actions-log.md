<!--
{
    "source": "https://docs.joomla.org/J4.x:User_Actions_Log",
    "title": "\u0391\u03c1\u03c7\u03b5\u03af\u03bf \u03ba\u03b1\u03c4\u03b1\u03b3\u03c1\u03b1\u03c6\u03ae\u03c2 \u03b5\u03bd\u03b5\u03c1\u03b3\u03b5\u03b9\u03ce\u03bd \u03c7\u03c1\u03b7\u03c3\u03c4\u03ce\u03bd",
    "description": " ",
    "author": ""
}
-->

## Εισαγωγή

Το στοιχείο Αρχείο καταγραφής ενεργειών χρηστών (com_actionlogs) παρέχει
την υποδομή για τη δημιουργία ενός αρχείου ελέγχου των δραστηριοτήτων του
ιστότοπου. Οι ενέργειες που καταγράφονται μπορούν να ρυθμιστούν λεπτομερώς
από τον διαχειριστή του ιστότοπου. Οι επεκτάσεις τρίτων μπορούν να
συνδεθούν με το στοιχείο για να προσθέσουν προσαρμοσμένα μηνύματα ή να
επιτρέψουν στο σύστημα να επεξεργάζεται τυπικές ενέργειες διαχειριστή.

**Σημείωση:** Μόνο οι Υπερχρήστες έχουν πρόσβαση στο στοιχείο Αρχείο καταγραφής ενεργειών χρηστών.

## Αρχείο καταγραφής ενεργειών χρηστών

Για να προβάλετε τη λίστα του αρχείου καταγραφής ενεργειών χρηστών:

- Επιλέξτε **Χρήστες → Αρχείο καταγραφής ενεργειών χρηστών** από το μενού διαχείρισης.

![σελίδα λίστας αρχείου καταγραφής ενεργειών χρηστών](../../../el/images/users/user-actions-log/01-user-actions-log-list.png)

Από αυτήν τη σελίδα, ένας Υπερχρήστης έχει μια συνολική επισκόπηση όλων των
δραστηριοτήτων χρηστών που πραγματοποιούνται σε έναν ιστότοπο.

- Εξαγωγή επιλεγμένων ως CSV: αυτό το κουμπί εξάγει μόνο τα στοιχεία που έχουν επιλεγεί στην ορατή λίστα.
- Εξαγωγή όλων ως CSV: αυτό το κουμπί εξάγει όλες τις εγγραφές. Τα φίλτρα αγνοούνται.
- Διαγραφή: αυτό το κουμπί διαγράφει τα επιλεγμένα στοιχεία.
- Εκκαθάριση αρχείου καταγραφής: αυτό το κουμπί διαγράφει όλες τις καταχωρίσεις του αρχείου καταγραφής.
- Επιλογές: μια φόρμα διαμόρφωσης για τον καθορισμό των επιλογών καταγραφής.

## Επιλογές

Η φόρμα Αρχείο καταγραφής ενεργειών χρηστών: Επιλογές επιτρέπει στον
Υπερχρήστη να επιλέξει ποια συμβάντα θα καταγράφονται και αν θα
περιλαμβάνονται διευθύνσεις IP στα δεδομένα του αρχείου καταγραφής.

![σελίδα επιλογών αρχείου καταγραφής ενεργειών χρηστών](../../../el/images/users/user-actions-log/02-user-actions-log-options.png)

## Πρόσθετα

Το σύστημα καταγραφής ενεργειών χρησιμοποιεί διάφορα πρόσθετα:

### Αρχείο καταγραφής ενεργειών - Joomla

Όταν είναι ενεργοποιημένο, αυτό το πρόσθετο καταγράφει τις βασικές ενέργειες
των χρηστών, συμπεριλαμβανομένων ενεργειών όπως η σύνδεση/αποσύνδεση, η
ενημέρωση άρθρου και η προσθήκη ενθέματος. Το πρόσθετο δεν έχει
παραμέτρους,

### Σύστημα - Αρχείο καταγραφής ενεργειών χρηστών

Όταν είναι ενεργοποιημένο, αυτό το πρόσθετο καθορίζει τον αριθμό των ημερών
μετά την παρέλευση των οποίων θα διαγράφονται τα αρχεία καταγραφής. Η τιμή
μηδέν σημαίνει ότι τα αρχεία καταγραφής δεν θα διαγράφονται ποτέ
αυτόματα.

### Απόρρητο - Αρχεία καταγραφής ενεργειών

Όταν είναι ενεργοποιημένο, αυτό το πρόσθετο εξάγει τα δεδομένα του αρχείου
καταγραφής ενεργειών για το αίτημα απορρήτου ενός χρήστη.

## Ένθεμα τελευταίων ενεργειών

Αυτό το ένθεμα εμφανίζεται μόνο στους Υπερχρήστες στον αρχικό Πίνακα ελέγχου.

![ένθεμα αρχείου καταγραφής ενεργειών χρηστών](../../../el/images/users/user-actions-log/03-user-actions-log-module.png)

## Πώς να συνδέσετε μια επέκταση με το σύστημα

Μπορείτε ελεύθερα να επεξεργαστείτε αυτήν την ενότητα βελτιώνοντας ή διορθώνοντάς την.

### Script εγκατάστασης στοιχείου

Προσθέστε την επέκταση στον πίνακα (`#__action_logs_extensions`), ώστε να
εμφανίζεται στη διαμόρφωση των αρχείων καταγραφής ενεργειών χρηστών.
```php
            $extension = 'com_mycomponent';
            $db = Factory::getDbo();
            $db->setQuery(' INSERT into #__action_logs_extensions (extension) VALUES ('.$db->Quote($extension).') ' );
            try {
                // If it fails, it will throw a RuntimeException
                $result = $db->execute();
            } catch (RuntimeException $e) {
                Factory::getApplication()->enqueueMessage($e->getMessage());
                return false;
            }
```

Προσθέστε τη διαμόρφωση της επέκτασης στον πίνακα (`#__action_log_config`), ώστε
να καταγράφονται τα δεδομένα των ενεργειών σας.
```php
           $logConf = new stdClass();
            $logConf->id = 0;
            $logConf->type_title = 'transaction';
            $logConf->type_alias = $extension;
            $logConf->id_holder = 'id';
            $logConf->title_holder = 'trans_desc';
            $logConf->table_name = '#__mycomponent_transaction';
            $logConf->text_prefix = 'COM_MYCOMPONENT_TRANSACTION';

            try {
                // If it fails, it will throw a RuntimeException
                // Insert the object into the table.
                $result = Factory::getDbo()->insertObject('#__action_log_config', $logConf);
            } catch (RuntimeException $e) {
                Factory::getApplication()->enqueueMessage($e->getMessage());
                return false;
            }
```

Φυσικά, θα ήταν καλύτερο να πραγματοποιήσετε ορισμένους ελέγχους για να
διασφαλίσετε ότι η εγγραφή δεν υπάρχει ήδη.

### Βοηθητικό στοιχείου

Σε αυτό το παράδειγμα, το βοηθητικό του στοιχείου χρησιμοποιείται για την
αποθήκευση των ενεργειών.
```php
       /**
         * Record transaction details in log record
         * @param   object  $user    Saves getting the current user again.
         * @param   int     $tran_id  The transaction id just created or updated
         * @param   int     $id  Passed id reference from the form to identify if new record
         * @return  boolean True
         */
        public static function recordActionLog($user = null, $tran_id = 0, $id = 0)
        {
                // get the component details such as the id
            $extension =  MycomponentHelper::getExtensionDetails('com_mycomponent');
            // get the transaction details for use in the log for easy reference
            $tran = MycomponentHelper::getTransaction($tran_id);
            $con_type = "transaction";
            if ($id === 0) { $type = 'New '; } else { $type = 'Update '; }

            $message = array();
            $message['action'] = $con_type;
            $message['type'] = $type . $tran->tran_type . ' - '.$tran->tran_desc . ' $' . $tran->tran_amount;
            $message['id'] = $tran->id;
            $message['title'] = $extension->name;
            $message['extension_name'] = $extension->name;
            $message['itemlink'] = "index.php?option=com_mycomponent&task=transaction.edit&id=".$tran->id;
            $message['userid'] = $user->id;
            $message['username'] = $user->username;
            $message['accountlink'] = "index.php?option=com_users&task=user.edit&id=".$user->id;

            $messages = array($message);

            $messageLanguageKey = Text::_('COM_MYCOMPONENT_TRANSACTION_LINK');
            $context = $extension->name.'.'.$con_type;

            $fmodel = MycomponentHelper::getForeignModel('Actionlog', 'ActionlogsModel');

            $fmodel->addLog($messages, $messageLanguageKey, $context, $user->id);

            return true;
        }

        /**
         * Get the Model from another component for use
         * @param   string  $name    The model name. Optional. Default to my own for safety.
         * @param   string  $prefix  The class prefix. Optional
         * @param   array   $config  Configuration array for model. Optional
         * @return object   The model
         */
        public function getForeignModel($name = 'Transaction', $prefix = 'MycomponentModel', $config = array('ignore_request' => true))
        {
            \Joomla\CMS\MVC\Model\ItemModel::addIncludePath(JPATH_ADMINISTRATOR . '/components/com_actionlogs/models', 'ActionlogsModelActionlog');
            $fmodel = \Joomla\CMS\MVC\Model\ItemModel::getInstance($name, $prefix, $config);

            return $fmodel;
        }
```

### Φόρμα συναλλαγής δημόσιου τμήματος

Τώρα που έχουν τεθούν οι βάσεις, πρέπει απλώς να ενεργοποιήσουμε τη
διαδικασία. Καταγράφουμε πληροφορίες σχετικά με μια συναλλαγή που
δημιουργείται ή ενημερώνεται και έχουμε ένα μοντέλο με το όνομα
`transactionform.php`. Στη μέθοδο Save θέλουμε να καταγράψουμε μια
ενέργεια.
```php
       // So the code above this point checks and does what it should do and then after the successful save of the record, we check for the parameter setting to see if logging is required, we pass key elements to recordActionLog.
            $table = $this->getTable();

            if ($table->save($data) === true) {

                /* ---------------------------------------------------------------- */
                // trigger transaction log if required
                $act_log = $params->get('act_log', 0);
                if ($act_log && $table->id) {
                    // gather information and log in a new action log record
                    MycomponentHelper::recordActionLog($user, $table->id, $data['id']);
                }
                /* ---------------------------------------------------------------- */

                return $table->id;
            } else {
                return false;
            }
```

### Αρχείο γλώσσας

Τέλος, για να διευκολύνουμε την εμφάνιση της λίστας αρχείου καταγραφής
ενεργειών στην πλευρά διαχείρισης του Joomla, θέλουμε να ορίσουμε ορισμένα
βασικά στοιχεία δεδομένων που θα εμφανίζονται στο αρχείο γλώσσας
en-GB/com_mycomponent.ini.
```ini
    COM_MYCOMPONENT_TRANSACTION_LINK="User {username} created a transaction ( {type} )"
```

*Μεταφράστηκε από το openai.com*

