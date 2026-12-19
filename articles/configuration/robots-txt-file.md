<!--
{
    "source": "https://docs.joomla.org/Robots.txt_file",
    "title": "\u03a4\u03bf \u03b1\u03c1\u03c7\u03b5\u03af\u03bf robots.txt",
    "description": " ",
    "author": ""
}
-->

## Σχετικά με τα ρομπότ

Τα ρομπότ ιστού, γνωστά επίσης ως ανιχνευτές, περιηγητές ιστού ή αράχνες, είναι
προγράμματα που περιηγούνται αυτόματα στον ιστό. Μεταξύ άλλων χρήσεων, οι μηχανές
αναζήτησης τα χρησιμοποιούν για την ευρετηρίαση του περιεχομένου του ιστού.

Το αρχείο robots.txt υλοποιεί το 
[Πρωτόκολλο αποκλεισμού ρομπότ](https://en.wikipedia.org/wiki/Robots_exclusion_standard),
το οποίο επιτρέπει σε έναν διαχειριστή ιστοτόπου να ορίσει ποια τμήματα του ιστοτόπου δεν πρέπει 
να ελέγχονται από συγκεκριμένους πράκτορες χρήστη ρομπότ. Για παράδειγμα, η πρόσβαση στο
περιεχόμενο των δημόσιων σελίδων επιτρέπεται συνήθως, αλλά η πρόσβαση σε καταλόγους cgi,
ιδιωτικούς και προσωρινούς καταλόγους, οι σελίδες των οποίων δεν πρέπει να ευρετηριάζονται,
συχνά απαγορεύεται.

## Πού να τοποθετήσετε το αρχείο *robots.txt*

Ένα τυπικό αρχείο *robots.txt* περιλαμβάνεται στη ρίζα του Joomla. Το
αρχείο *robots.txt* πρέπει να βρίσκεται στη ρίζα του τομέα ή του υποτομέα και
πρέπει να ονομάζεται `robots.txt`.

### Joomla σε υποκατάλογο

Ένα αρχείο robots.txt που βρίσκεται σε υποκατάλογο δεν είναι έγκυρο. Τα ρομπότ ελέγχουν αυτό
το αρχείο μόνο στη ρίζα του τομέα. Αν ο ιστότοπος Joomla έχει εγκατασταθεί μέσα σε έναν υποκατάλογο,
όπως *example.com/joomla/*, το αρχείο *robots.txt* **πρέπει** να μετακινηθεί στη ρίζα του ιστοτόπου, στη διεύθυνση
*example.com/robots.txt*.

**Σημείωση:** Στο αρχείο robots.txt, το όνομα του υποκαταλόγου **πρέπει** να προηγείται οποιασδήποτε
διαδρομής του Joomla που δεν επιτρέπεται. Για παράδειγμα, ο κανόνας απαγόρευσης για τον κατάλογο `/administrator/`
**πρέπει** να αλλάξει ώστε να είναι `Disallow: /joomla/administrator/`.

## Περιεχόμενα του *robots.txt* του Joomla

Αυτά είναι τα περιεχόμενα ενός [τυπικού αρχείου robots.txt του Joomla](https://raw.githubusercontent.com/joomla/joomla-cms/refs/heads/5.2-dev/robots.txt.dist):

```
# If the Joomla site is installed within a folder
# eg www.example.com/joomla/ then the robots.txt file
# MUST be moved to the site root
# eg www.example.com/robots.txt
# AND the joomla folder name MUST be prefixed to all of the
# paths.
# eg the Disallow rule for the /administrator/ folder MUST
# be changed to read
# Disallow: /joomla/administrator/
#
# For more information about the robots.txt standard, see:
# https://www.robotstxt.org/orig.html

User-agent: *
Disallow: /administrator/
Disallow: /api/
Disallow: /bin/
Disallow: /cache/
Disallow: /cli/
Disallow: /components/
Disallow: /includes/
Disallow: /installation/
Disallow: /language/
Disallow: /layouts/
Disallow: /libraries/
Disallow: /logs/
Disallow: /modules/
Disallow: /plugins/
Disallow: /tmp/
```

## Αποκλεισμός ρομπότ

Μπορείτε να εξαιρέσετε καταλόγους ή να αποκλείσετε ρομπότ από τον ιστότοπό σας προσθέτοντας έναν
κανόνα Disallow στο αρχείο *robots.txt*. Για παράδειγμα, για να αποτρέψετε οποιαδήποτε
ρομπότ από την επίσκεψη στον κατάλογο */tmp*, προσθέστε αυτόν τον κανόνα:

    Disallow: /tmp/

Δείτε επίσης:

- [Αποκλεισμός πρόσβασης στο περιεχόμενό σας](https://support.google.com/webmasters/topic/4598466?hl=en&amp;ref_topic=9427949)
  στο Κέντρο βοήθειας της Google.

## Έλεγχος σύνταξης

Για τον έλεγχο της σύνταξης μπορείτε να χρησιμοποιήσετε ένα εργαλείο επικύρωσης για αρχεία
*robots.txt*. Δοκιμάστε ένα από τα εξής:

- [Ελέγξτε το <em>robots.txt</em> σας με το εργαλείο δοκιμής robots.txt](https://support.google.com/webmasters/answer/6062598) της Google.
- [Έλεγχος <em>robots.txt</em>](http://www.searchenginepromotionhelp.com/m/robots-text-tester/robots-checker.php) από το Search Engine Promotion Help.

### Γενικές πληροφορίες

- [Οι σελίδες των ρομπότ του ιστού](http://www.robotstxt.org/) είναι ο κύριος ιστότοπος για το *robots.txt*.
- [Ένα πρότυπο για τον αποκλεισμό ρομπότ](http://www.robotstxt.org/orig.html) είναι το αρχικό πρότυπο.
- [Προδιαγραφές ετικέτας meta robots, data-nosnippet και X-Robots-Tag](https://developers.google.com/search/docs/advanced/robots/robots_meta_tag)

*Μεταφράστηκε από το openai.com*

