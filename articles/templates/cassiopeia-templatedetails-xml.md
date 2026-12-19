<!--
{
    "source": "https://docs.joomla.org/J4.x:Cassiopeia_templateDetails.xml",
    "title": "Cassiopeia templateDetails.xml",
    "description": " ",
    "author": ""
}
-->

## Τοποθεσία και σκοπός

Μπορείτε να δείτε ένα παράδειγμα ενός αρχείου `templateDetails.xml` στο
**Σύστημα → Πρότυπα ιστότοπου → Λεπτομέρειες και αρχεία Cassiopeia**. Μπορείτε
να το επεξεργαστείτε και εκεί, αν έχετε σοβαρό λόγο να το κάνετε. Διαφορετικά,
αφήστε το ήσυχο! Κάθε πρότυπο έχει ένα τέτοιο αρχείο και ένα θυγατρικό πρότυπο
αρχικά αποτελείται από μια δομή αρχείων που περιέχει μόνο αυτό το αρχείο.

Το αρχείο `templateDetails.xml` περιέχει τα δεδομένα που χρειάζεται το Joomla!
για τη διαχείριση και την εμφάνιση του προτύπου. Σε αυτά περιλαμβάνονται
μεταδεδομένα που χρησιμοποιούνται για την παροχή πληροφοριών σχετικά με το
πρότυπο, τις τοποθεσίες φακέλων και αρχείων, τις θέσεις λειτουργικών μονάδων
του προτύπου και τις επιλογές διαμόρφωσης που μπορούν να επιλέξουν οι χρήστες.
Το περιεχόμενο του αρχείου templateDetails.xml διαφέρει από πρότυπο σε πρότυπο.

## templateDetails.xml του προτύπου Cassiopeia

Τα αρχεία σε μορφή xml έχουν μια σαφώς καθορισμένη δομή. Ένα αρχείο xml πρέπει
να έχει τη σωστή σύνταξη, διαφορετικά δεν θα λειτουργεί!

### Μορφή XML

Η πρώτη γραμμή κάθε `templateDetails.xml` πρέπει να ξεκινά με τον ορισμό
doctype της XML.

Η επόμενη γραμμή ενημερώνει το Joomla! ότι τα δεδομένα σε αυτό το αρχείο
αφορούν μια επέκταση προτύπου ιστότοπου. Όλα τα δεδομένα του προτύπου
περιέχονται μέσα στις ετικέτες ανοίγματος και κλεισίματος.

```xml
<extension type="template" client="site">
...
</extension>
```

### Μεταδεδομένα

Η πρώτη ενότητα των δεδομένων του προτύπου συνήθως καθορίζει πληροφορίες για
το πρότυπο, όπως: ονόματα, ημερομηνίες, στοιχεία επικοινωνίας, πνευματικά
δικαιώματα, αριθμό έκδοσης και περιγραφή.

```xml
<extension version="3.1" type="template" client="site">
    <name>cassiopeia</name>
    <version>1.0</version>
    <creationDate>2017-02</creationDate>
    <author>Joomla! Project</author>
    <authorEmail>admin@joomla.org</authorEmail>
    <copyright>(C) 2017 Open Source Matters, Inc.</copyright>
    <description>TPL_CASSIOPEIA_XML_DESCRIPTION</description>
    <inheritable>1</inheritable>
```

Παρατηρήστε ότι ένα πρότυπο που μπορεί να έχει θυγατρικά πρότυπα έχει την τιμή
ineritable ορισμένη σε 1. Τα θυγατρικά πρότυπα έχουν αυτή την τιμή ορισμένη σε
0. Αυτά τα δεδομένα χρησιμοποιούνται στη λίστα Πρότυπα: Πρότυπα (Ιστότοπος),
όπως φαίνεται παρακάτω.

![λίστα προτύπων ιστότοπου](../../../en/images/templates/cassiopeia-templatedetails-xml/01-templates-list.png)

Η περιγραφή περιέχει ένα κλειδί γλώσσας και όχι το πραγματικό αλφαριθμητικό
κείμενο της περιγραφής. Το κλειδί αντικαθίσταται από το κείμενο που λαμβάνεται
από ένα αρχείο γλώσσας κατά τον χρόνο εκτέλεσης. Τα αρχεία γλώσσας ορίζονται
στην ενότητα γλώσσας του `templateDetails.xml`.

![φόρμα επεξεργασίας στυλ προτύπων](../../../en/images/templates/cassiopeia-templatedetails-xml/02-templates-edit-style.png)

### Φάκελοι και αρχεία

Οι φάκελοι και τα αρχεία του προτύπου Cassiopeia αποθηκεύονται σε δύο
ξεχωριστές τοποθεσίες. Τα αρχεία php και τα σχετικά αρχεία αποθηκεύονται στον
φάκελο site/templates. Τα αρχεία πολυμέσων (css, εικόνες, js και scss)
αποθηκεύονται στον φάκελο site/media. Αυτές οι τοποθεσίες ορίζονται στο
αρχείο xml ως εξής:

```xml
    <files>
        <filename>component.php</filename>
        <filename>error.php</filename>
        <filename>index.php</filename>
        <filename>joomla.asset.json</filename>
        <filename>offline.php</filename>
        <filename>templateDetails.xml</filename>
        <folder>html</folder>
    </files>
    <media destination="templates/site/cassiopeia" folder="media">
        <folder>js</folder>
        <folder>css</folder>
        <folder>scss</folder>
        <folder>images</folder>
    </media>
```

Αυτό είναι το μοτίβο που συναντάται σε όλα τα σύγχρονα πρότυπα Joomla 4 και 5.
Η δομή μπορεί να εμφανιστεί στη φόρμα Πρότυπα: Προσαρμογή (Cassiopeia):

![σελίδα προσαρμογής προτύπων cassiopeia](../../../en/images/templates/cassiopeia-templatedetails-xml/03-templates-customise-cassiopeia.png)

### Θέσεις λειτουργικών μονάδων

Οι διαθέσιμες θέσεις λειτουργικών μονάδων ορίζονται ως εξής:

```xml
    <positions>
        <position>topbar</position>
        <position>below-top</position>
        <position>menu</position>
        <position>search</position>
        <position>banner</position>
        <position>top-a</position>
        <position>top-b</position>
        <position>main-top</position>
        <position>main-bottom</position>
        <position>breadcrumbs</position>
        <position>sidebar-left</position>
        <position>sidebar-right</position>
        <position>bottom-a</position>
        <position>bottom-b</position>
        <position>footer</position>
        <position>debug</position>
    </positions>
```

Κάθε ετικέτα δημιουργεί μια θέση λειτουργικής μονάδας που είναι διαθέσιμη
στη λίστα θέσεων μιας φόρμας επεξεργασίας λειτουργικής μονάδας. Η απλή μορφή
της λίστας θέσεων σημαίνει ότι μπορεί να προσαρμοστεί εύκολα. Για παράδειγμα,
για να προσθέσετε μια νέα θέση λειτουργικής μονάδας στη λίστα **σε ένα
θυγατρικό πρότυπο**, απλώς προσθέστε μια νέα ετικέτα μέσα στην ετικέτα, με ένα
μοναδικό όνομα χρησιμοποιώντας μόνο πεζά γράμματα χωρίς κενά. Έχετε υπόψη ότι
αυτό προσθέτει τη θέση μόνο στις φόρμες επεξεργασίας λειτουργικών μονάδων και
ότι απαιτείται πρόσθετη ανάπτυξη σε άλλα αρχεία του προτύπου για την εμφάνιση
της νέας θέσης στο εμπρόσθιο τμήμα του ιστότοπου.

Το Cassiopeia έχει αρκετές θέσεις προτύπου! Αν νομίζετε ότι χρειάζεστε μία
επιπλέον, πιθανότατα κάνετε λάθος. Να θυμάστε ότι οποιοσδήποτε αριθμός
λειτουργικών μονάδων μπορεί να αντιστοιχιστεί σε μία θέση και να ταξινομηθεί
σε σειρά στη σελίδα λίστας Λειτουργικών μονάδων. Διαθέσιμες θέσεις:

![διάγραμμα θέσεων προτύπου Cassiopeia](../../../en/images/templates/cassiopeia-templatedetails-xml/04-cassiopeia-template-positions.png)

Μπορείτε επίσης να δείτε τις θέσεις λειτουργικών μονάδων σε οποιοδήποτε
πρότυπο: από το **Σύστημα → Πρότυπα ιστότοπου**, επιλέξτε το κουμπί Επιλογές
στη γραμμή εργαλείων. Στη φόρμα Επιλογές ορίστε το πεδίο Προεπισκόπηση θέσεων
λειτουργικών μονάδων σε Ενεργοποιημένο. Αποθηκεύστε και κλείστε. Μεταβείτε
στον ιστότοπό σας και προσθέστε ?tp=1 στο τέλος οποιουδήποτε url (ή
&tp=1 αν υπάρχει ήδη ένα ? στο url). Το Joomla θα εμφανίσει όλες τις
διαθέσιμες θέσεις προτύπου, ακόμη και εκείνες που δεν έχουν χρησιμοποιηθεί:

![θέσεις προτύπου Cassiopeia](../../../en/images/templates/cassiopeia-templatedetails-xml/05-templates-template-positions-by-tp.png)

### Γλώσσες

Τα αρχεία γλώσσας επιτρέπουν τη μετάφραση στατικού κειμένου στο πρότυπο. Το
αρχείο tpl_cassiopeia.ini περιέχει μεταφράσεις από κλειδιά σε κείμενο για το
κείμενο που θα εμφανίζεται στον χρήστη. Το αρχείο tpl_cassiopeia.sys.ini
περιέχει μεταφράσεις από κλειδιά σε κείμενο για το κείμενο που θα εμφανίζεται
στον διαχειριστή.

```xml
    <languages folder="language">
        <language tag="en-GB">en-GB/tpl_cassiopeia.ini</language>
        <language tag="en-GB">en-GB/tpl_cassiopeia.sys.ini</language>
    </languages>
```

Τα αρχεία γλώσσας για την προεπιλεγμένη αγγλική γλώσσα GB αποθηκεύονται στον
φάκελο site/language/en-GB/. Άλλες γλώσσες αποθηκεύονται με παρόμοιο τρόπο σε
αρχεία με τον κατάλληλο κωδικό γλώσσας ISO, για παράδειγμα fr-FR για τα
γαλλικά στη Γαλλία ή de-DE για τα γερμανικά στη Γερμανία (ο οποίος μπορεί να
διαφέρει από τα ελβετικά γερμανικά και τα αυστριακά γερμανικά).

### Επιλογές

Ένα πρότυπο μπορεί να προσφέρει επιλογές εμφάνισης, οι οποίες μπορούν να επιλεγούν από τον
Διαχειριστή στη φόρμα Πρότυπο: Επεξεργασία στυλ. Για παράδειγμα, η
καρτέλα Για προχωρημένους του προτύπου Cassiopeia επιτρέπει σε έναν
Διαχειριστή να αλλάξει την επωνυμία, να προσθέσει ένα λογότυπο, να επιλέξει ένα σχήμα
γραμματοσειρών και πολλά άλλα.

![φόρμα επεξεργασίας στυλ προτύπων, καρτέλα για προχωρημένους](../../../en/images/templates/cassiopeia-templatedetails-xml/06-templates-edit-style-advanced.png)

Οι επιλογές του προτύπου ορίζονται μέσα σε μια δομή που δημιουργεί πεδία
μέσα σε ομάδες πεδίων. Κάθε ομάδα πεδίων εμφανίζεται ως καρτέλα στη φόρμα
επεξεργασίας. Αυτή είναι η δομή που δημιουργεί την καρτέλα Για προχωρημένους
που φαίνεται παραπάνω.

```xml
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
                ...
            </fieldset>
        </fields>
    </config>
```

Οι μεμονωμένες επιλογές ορίζονται με την ετικέτα `<field>`. Κάθε `<fieldset>`,
καθώς και κάθε παράμετρος `<field>` μέσα σε ένα `<fieldset>`, απαιτεί ένα μοναδικό
όνομα που ορίζεται από ένα χαρακτηριστικό **name**. Αυτό το όνομα
ορίζει την ίδια την παράμετρο και χρησιμοποιείται για τη μεταβίβαση ρυθμίσεων στα
αρχεία του front end. Κάθε παράμετρος περιέχει επίσης ένα χαρακτηριστικό
**label** και ένα χαρακτηριστικό **description**. Το κείμενο της ετικέτας εμφανίζεται μαζί με την
παράμετρο στην οθόνη ρυθμίσεων, για να προσδιορίζει σε τι χρησιμοποιείται η
ρύθμιση, ενώ πιο λεπτομερείς πληροφορίες μπορούν να περιληφθούν στην περιγραφή.

Ένα πεδίο παραμέτρου μπορεί να είναι ουσιαστικά οποιοσδήποτε τύπος εισαγωγής
φόρμας με τις αντίστοιχες επιλογές. Αυτό επιλέγεται από το χαρακτηριστικό **type**.
Τυχόν απαραίτητες επιλογές, όπως επιλογές κουμπιών radio ή λίστας επιλογών,
ορίζονται σε ετικέτες `<option>`. Τα ονόματα κλάσεων CSS μπορούν να οριστούν με το
χαρακτηριστικό **class** και μια προεπιλεγμένη τιμή μπορεί να οριστεί με τη χρήση του
χαρακτηριστικού **default**.

Παρακάτω παρατίθενται οι ορισμοί επιλογών στο προεπιλεγμένο πρότυπο Cassiopeia. Σε
αυτό το παράδειγμα, όλες οι ετικέτες, οι περιγραφές και οι επιλογές χρησιμοποιούν
ορισμούς συμβολοσειρών γλώσσας από τα αρχεία γλώσσας που ορίστηκαν στην προηγούμενη
ενότητα, καθώς και ορισμένους από τον πυρήνα του Joomla!, ώστε να μπορούν να
μεταφραστούν σε διαφορετικές γλώσσες, όπως απαιτείται.

```xml
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="logoFile"
                    type="media"
                    default=""
                    label="TPL_CASSIOPEIA_LOGO_LABEL"
                    showon="brand:1"
                />

                <field
                    name="siteTitle"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TITLE"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="siteDescription"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TAGLINE_LABEL"
                    description="TPL_CASSIOPEIA_TAGLINE_DESC"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="useFontScheme"
                    type="groupedlist"
                    label="TPL_CASSIOPEIA_FONT_LABEL"
                    default="0"
                    >
                    <option value="0">JNONE</option>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_LOCAL">
                        <option value="media/templates/site/cassiopeia/css/global/fonts-local_roboto.css">Roboto (local)</option>
                    </group>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_WEB">
                        <option value="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@100;300;400;700&amp;display=swap">Fira Sans (web)</option>
                        <option value="https://fonts.googleapis.com/css2?family=Noto+Sans:wght@100;300;400;700&amp;family=Roboto:wght@100;300;400;700&amp;display=swap">Roboto + Noto Sans (web)</option>
                    </group>
                </field>

                <field
                    name="noteFontScheme"
                    type="note"
                    description="TPL_CASSIOPEIA_FONT_NOTE_TEXT"
                    class="alert alert-warning"
                />

                <field
                    name="colorName"
                    type="filelist"
                    label="TPL_CASSIOPEIA_COLOR_NAME_LABEL"
                    default="colors_standard"
                    fileFilter="^custom.+[^min]\.css$"
                    exclude="^colors.+"
                    stripext="true"
                    hide_none="true"
                    hide_default="true"
                    directory="media/templates/site/cassiopeia/css/global/"
                    validate="options"
                    >
                    <option value="colors_standard">TPL_CASSIOPEIA_COLOR_NAME_STANDARD</option>
                    <option value="colors_alternative">TPL_CASSIOPEIA_COLOR_NAME_ALTERNATIVE</option>
                </field>

                <field
                    name="fluidContainer"
                    type="radio"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    label="TPL_CASSIOPEIA_FLUID_LABEL"
                    >
                    <option value="0">TPL_CASSIOPEIA_STATIC</option>
                    <option value="1">TPL_CASSIOPEIA_FLUID</option>
                </field>

                <field
                    name="stickyHeader"
                    type="radio"
                    label="TPL_CASSIOPEIA_STICKY_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="backTop"
                    type="radio"
                    label="TPL_CASSIOPEIA_BACKTOTOP_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
            </fieldset>
        </fields>
    </config>
```

Σε αυτό το παράδειγμα, η ετικέτα `<fieldset name="advanced">` περικλείει όλες τις
παραμέτρους και χρησιμοποιεί το χαρακτηριστικό **name** για να
δημιουργήσει την καρτέλα *Για προχωρημένους* στη διεπαφή. Το μόνο που απαιτείται για
τη δημιουργία μιας ακόμη καρτέλας στη διεπαφή είναι μια ακόμη ετικέτα `<fieldset>` με
διαφορετικό χαρακτηριστικό **name**. Έχοντας αυτό υπόψη, είναι
σχετικά απλό να δημιουργήσετε όσες πρόσθετες καρτέλες και παραμέτρους χρειάζονται
σε ένα πρότυπο.

Μια πιθανή χρήση των πρόσθετων παραμέτρων είναι σε παρακάμψεις ή διατάξεις
είτε για γονικά είτε για θυγατρικά πρότυπα.

## Περίληψη

Αυτό είναι το αρχείο templateDetails.xml που χρησιμοποιείται από το Cassiopeia:

```xml
<?xml version="1.0" encoding="utf-8"?>
<extension type="template" client="site">
    <name>cassiopeia</name>
    <version>1.0</version>
    <creationDate>2017-02</creationDate>
    <author>Joomla! Project</author>
    <authorEmail>admin@joomla.org</authorEmail>
    <copyright>(C) 2017 Open Source Matters, Inc.</copyright>
    <description>TPL_CASSIOPEIA_XML_DESCRIPTION</description>
    <inheritable>1</inheritable>
    <files>
        <filename>component.php</filename>
        <filename>error.php</filename>
        <filename>index.php</filename>
        <filename>joomla.asset.json</filename>
        <filename>offline.php</filename>
        <filename>templateDetails.xml</filename>
        <folder>html</folder>
    </files>
    <media destination="templates/site/cassiopeia" folder="media">
        <folder>js</folder>
        <folder>css</folder>
        <folder>scss</folder>
        <folder>images</folder>
    </media>
    <positions>
        <position>topbar</position>
        <position>below-top</position>
        <position>menu</position>
        <position>search</position>
        <position>banner</position>
        <position>top-a</position>
        <position>top-b</position>
        <position>main-top</position>
        <position>main-bottom</position>
        <position>breadcrumbs</position>
        <position>sidebar-left</position>
        <position>sidebar-right</position>
        <position>bottom-a</position>
        <position>bottom-b</position>
        <position>footer</position>
        <position>debug</position>
    </positions>
    <languages folder="language">
        <language tag="en-GB">en-GB/tpl_cassiopeia.ini</language>
        <language tag="en-GB">en-GB/tpl_cassiopeia.sys.ini</language>
    </languages>
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="logoFile"
                    type="media"
                    default=""
                    label="TPL_CASSIOPEIA_LOGO_LABEL"
                    showon="brand:1"
                />

                <field
                    name="siteTitle"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TITLE"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="siteDescription"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TAGLINE_LABEL"
                    description="TPL_CASSIOPEIA_TAGLINE_DESC"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="useFontScheme"
                    type="groupedlist"
                    label="TPL_CASSIOPEIA_FONT_LABEL"
                    default="0"
                    >
                    <option value="0">JNONE</option>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_LOCAL">
                        <option value="media/templates/site/cassiopeia/css/global/fonts-local_roboto.css">Roboto (local)</option>
                    </group>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_WEB">
                        <option value="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@100;300;400;700&amp;display=swap">Fira Sans (web)</option>
                        <option value="https://fonts.googleapis.com/css2?family=Noto+Sans:wght@100;300;400;700&amp;family=Roboto:wght@100;300;400;700&amp;display=swap">Roboto + Noto Sans (web)</option>
                    </group>
                </field>

                <field
                    name="noteFontScheme"
                    type="note"
                    description="TPL_CASSIOPEIA_FONT_NOTE_TEXT"
                    class="alert alert-warning"
                />

                <field
                    name="colorName"
                    type="filelist"
                    label="TPL_CASSIOPEIA_COLOR_NAME_LABEL"
                    default="colors_standard"
                    fileFilter="^custom.+[^min]\.css$"
                    exclude="^colors.+"
                    stripext="true"
                    hide_none="true"
                    hide_default="true"
                    directory="media/templates/site/cassiopeia/css/global/"
                    validate="options"
                    >
                    <option value="colors_standard">TPL_CASSIOPEIA_COLOR_NAME_STANDARD</option>
                    <option value="colors_alternative">TPL_CASSIOPEIA_COLOR_NAME_ALTERNATIVE</option>
                </field>

                <field
                    name="fluidContainer"
                    type="radio"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    label="TPL_CASSIOPEIA_FLUID_LABEL"
                    >
                    <option value="0">TPL_CASSIOPEIA_STATIC</option>
                    <option value="1">TPL_CASSIOPEIA_FLUID</option>
                </field>

                <field
                    name="stickyHeader"
                    type="radio"
                    label="TPL_CASSIOPEIA_STICKY_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="backTop"
                    type="radio"
                    label="TPL_CASSIOPEIA_BACKTOTOP_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
            </fieldset>
        </fields>
    </config>
</extension>
```

*Μεταφράστηκε από το openai.com*