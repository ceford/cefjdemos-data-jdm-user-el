<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "\u0394\u03b9\u03b1\u03c4\u03ae\u03c1\u03b7\u03c3\u03b7 \u03c4\u03c9\u03bd \u03c5\u03c0\u03bf\u03bc\u03b5\u03bd\u03bf\u03cd \u03b1\u03bd\u03bf\u03b9\u03c7\u03c4\u03ce\u03bd",
    "description": " ",
    "author": ""
}
-->

Μια λειτουργική μονάδα μενού μπορεί να χρησιμοποιηθεί για την εμφάνιση ενός οριζόντιου μενού (συνήθως στο επάνω μέρος της σελίδας) ή ενός κατακόρυφου μενού (συνήθως σε μια πλαϊνή στήλη, αριστερά ή δεξιά). Σε ένα οριζόντιο (επάνω) μενού δεν είναι επιθυμητό να διατηρείται το υπομενού ανοιχτό. Γι’ αυτό η προεπιλεγμένη συμπεριφορά μιας λειτουργικής μονάδας μενού είναι να κλείνει τα υπομενού κατά τη φόρτωση της σελίδας.

## Συμπεριφορά εναλλαγής κατάστασης *ανοιχτό*

Ωστόσο, σε ένα κατακόρυφο μενού (πλαϊνής στήλης), είναι συχνά επιθυμητό να παραμένει ανοιχτό ένα υπομενού όταν περιέχει το ενεργό στοιχείο μενού. Στο Joomla 6.0 εισήχθη μια νέα κλάση CSS, `nav-active-open`, ειδικά για να επιτρέπει τον έλεγχο του αν τα υπομενού θα ανοίγουν αυτόματα κατά τη φόρτωση της σελίδας για το ενεργό στοιχείο μενού. Η ρύθμιση αυτής της κλάσης καθιστά πλέον δυνατή την επίτευξη αυτού του αποτελέσματος. Η κλάση ορίζεται στη λειτουργική μονάδα μέσω του συστήματος διαχείρισης.

![ρύθμιση κλάσης μενού στο σύστημα διαχείρισης για το nav-active-open για εναλλαγή παραμονής ανοιχτού στο ενεργό μενού](../../../el/images/menus/keep-submenus-open/01-menu-class-setting.png)

## Πώς να δημιουργήσετε ένα μενού πλαϊνής στήλης χωρίς εναλλαγή αναπτυσσόμενου μενού

Αν θέλετε να διατηρείτε όλα τα υπομενού ανοιχτά, δεν χρειάζεστε εναλλαγή αναπτυσσόμενου μενού. Αντί γι’ αυτό, χρησιμοποιήστε μια [παράκαμψη προτύπου](jdocmanual?article=user/templates/template-overrides).

Έτσι υλοποιείται η συγκεκριμένη παράκαμψη προτύπου:

1. Αρχικά επιλέξτε Σύστημα → Πρότυπα → Πρότυπα ιστοτόπου στο μενού διαχείρισης και, στη συνέχεια, επιλέξτε το στοιχείο Λεπτομέρειες και αρχεία του Cassiopeia. Αυτό θα ανοίξει τη φόρμα Πρότυπα: Προσαρμογή (Cassiopeia).

2. Μεταβείτε στην καρτέλα Δημιουργία παρακάμψεων και επιλέξτε mod_menu:

![επιλογή παράκαμψης προτύπου μενού λειτουργικής μονάδας](../../../el/images/menus/keep-submenus-open/02-create-override-select-mod-menu.png)

Αυτό θα αντιγράψει όλα τα αρχεία διάταξης του μενού από τη λειτουργική μονάδα μενού στην παράκαμψη. Στη συνέχεια επιστρέφει στην καρτέλα Επεξεργαστής.

3. Στην καρτέλα Επεξεργαστής, αναπτύξτε τις καταχωρίσεις στην περιοχή HTML → mod_menu.  Εκεί θα βρείτε το αρχείο `default.php`. Ανοίξτε το αρχείο και αντιγράψτε τα περιεχόμενά του σε ασφαλές σημείο. Κλείστε το αρχείο.

4. Δημιουργήστε ένα νέο αρχείο στον φάκελο html → mod_menu. Δεν πρέπει να έχει όνομα που περιλαμβάνει κάτω παύλα. Σε αυτό το παράδειγμα το νέο αρχείο ονομάζεται `treedefault.php`. Αυτό σας επιτρέπει να επιλέξετε είτε την προεπιλεγμένη διάταξη μενού είτε αυτή την εναλλακτική διάταξη μενού σε οποιαδήποτε από τις λειτουργικές μονάδες μενού σας. Στην ακόλουθη λίστα αρχείων παράκαμψης, το αρχικό επισημαίνεται με κόκκινο περίγραμμα και η νέα εναλλακτική με πράσινο περίγραμμα.

![καρτέλα επεξεργασίας παράκαμψης mod_menu - άνοιγμα του default.php](../../../el/images/menus/keep-submenus-open/03-edit-mod-menu.png)

4. Επεξεργαστείτε το νέο αρχείο διάταξης. Τα ακόλουθα βήματα παρατίθενται με αντίστροφη σειρά, ώστε
να διατηρηθούν οι αριθμοί γραμμών κατά τη διαδικασία επεξεργασίας:

Αλλάξτε τη γραμμή 104 έτσι ώστε να περιέχει τα ακόλουθα:

```
        echo '<ul class="list-unstyled ps-3" aria-hidden="false">';
```

Αυτό διατηρεί το μενού ανοιχτό και προσθέτει εσοχή στα υπομενού.

Αντικαταστήστε τις γραμμές 98 - 101 με `break`

```php
                    echo '<button class="mod-menu__toggle-sub" aria-expanded="false">' .
                 break;
                    '<span class="icon-chevron-down" aria-hidden="true"></span>' .
                    '<span class="visually-hidden">' . Text::sprintf('MOD_MENU_TOGGLE_SUBMENU_LABEL', $item->title) . '</span>' .
                    '</button>';
```

Αφαιρέστε τις γραμμές 93 - 94

```php
                    echo '<span class="icon-chevron-down" aria-hidden="true">' .
                        '</span></button>';
```

Αφαιρέστε τις γραμμές 66-71

```php
    // The next item is deeper - add toggle only here it is a heading or separator
    if ($item->deeper && (int) $item->level === $startLevel && in_array($item->type, ['separator', 'heading'])) {
        // Add a toggle button.
        echo '<button class="mod-menu__toggle-sub" aria-expanded="false">';
    }
```

Αφαιρέστε τις γραμμές 15 - 20

```php
/** @var Joomla\CMS\WebAsset\WebAssetManager $wa */
$wa = $app->getDocument()->getWebAssetManager();
$wa->getRegistry()->addExtensionRegistryFile('mod_menu');
$wa->usePreset('mod_menu.menu');
```

Αυτό είναι το πλήρες αρχείο παράκαμψης `treedefault.php`:

```
<?php

/**
 * @package     Joomla.Site
 * @subpackage  mod_menu
 *
 * @copyright   (C) 2009 Open Source Matters, Inc. <https://www.joomla.org>
 * @license     GNU General Public License version 2 or later; see LICENSE.txt
 */

defined('_JEXEC') or die;

use Joomla\CMS\Helper\ModuleHelper;
use Joomla\CMS\Language\Text;

$tagId      = $params->get('tag_id', '') ?: 'mod-menu' . $module->id;
$id         = ' id="' . htmlspecialchars($tagId, ENT_QUOTES, 'UTF-8') . '"';
$startLevel = (int) $params->get('startLevel', 1);

// The menu class is deprecated. Use mod-menu instead
?>
<ul<?php echo $id; ?> class="mod-menu mod-list nav <?php echo $class_sfx; ?>">
<?php foreach ($list as $i => &$item) {
    $itemParams = $item->getParams();
    $class      = 'nav-item item-' . $item->id;

    if ($item->id == $default_id) {
        $class .= ' default';
    }

    if ($item->id == $active_id || ($item->type === 'alias' && $itemParams->get('aliasoptions') == $active_id)) {
        $class .= ' current';
    }

    if (in_array($item->id, $path)) {
        $class .= ' active';
    } elseif ($item->type === 'alias') {
        $aliasToId = $itemParams->get('aliasoptions');

        if (count($path) > 0 && $aliasToId == $path[count($path) - 1]) {
            $class .= ' active';
        } elseif (in_array($aliasToId, $path)) {
            $class .= ' alias-parent-active';
        }
    }

    if ($item->type === 'separator') {
        $class .= ' divider';
    }

    if ($item->deeper) {
        $class .= ' deeper';
    }

    if ($item->parent) {
        $class .= ' parent';
    }

    echo '<li class="' . $class . '">';

    switch ($item->type) :
        case 'separator':
        case 'component':
        case 'heading':
            require ModuleHelper::getLayoutPath('mod_menu', 'default_' . $item->type);
            break;
        default:
            require ModuleHelper::getLayoutPath('mod_menu', 'default_url');
            break;
    endswitch;

    // The next item is deeper.
    if ($item->deeper) {
        // Check type - add only on first level
        // @todo aria-label - set in menu item ???
        if ((int) $item->level === $startLevel) {
            switch ($item->type) {
                case 'heading':
                case 'separator':
                    break;

                default:
                    break;
            }
        }
        echo '<ul class="list-unstyled ps-3" aria-hidden="false">';
    } elseif ($item->shallower) {
        // The next item is shallower.
        echo '</li>';
        echo str_repeat('</ul></li>', $item->level_diff);
    } else {
        // The next item is on the same level.
        echo '</li>';
    }
}
?></ul>
```

## Αποτέλεσμα

Το αποτέλεσμα είναι μια απλή λίστα, χωρίς λειτουργία εναλλαγής για τη λειτουργική μονάδα μενού πλευρικής στήλης, όπως φαίνεται εδώ στα αριστερά:

![αποτέλεσμα με παράκαμψη προτύπου - απλή λίστα χωρίς κουμπιά και λειτουργία εναλλαγής](../../../el/images/menus/keep-submenus-open/05-site-result.png)

*Μεταφράστηκε από το openai.com*

