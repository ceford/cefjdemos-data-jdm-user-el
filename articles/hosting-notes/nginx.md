<!--
{
    "source": "https://docs.joomla.org/Nginx",
    "title": "Nginx",
    "description": " ",
    "author": ""
}
-->

<a href="http://nginx.org/"
rel="nofollow noreferrer noopener">Nginx</a> είναι ένας ελαφρύς διακομιστής Web
που τροφοδοτεί
<a href="https://en.wikipedia.org/wiki/Nginx"
rel="nofollow noreferrer noopener">περίπου το 33%</a> των διακομιστών Web
σε όλους τους τομείς. Εκτός αν έχετε συγκεκριμένες απαιτήσεις που
επιβάλλουν τη χρήση ενός βαρύτερου διακομιστή Web όπως ο Apache,
είναι πολύ καλύτερο να χρησιμοποιήσετε το Nginx.

Παρακάτω θα βρείτε οδηγίες για την εκτέλεση του Joomla! με το <a
href="https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/"
rel="nofollow noreferrer noopener">Παράδειγμα PHP FastCGI</a>.

## Εγκατάσταση του Nginx

Για το Ubuntu, εκτελέστε *aptitude install Nginx*. Για άλλες διανομές, εκτελέστε
τον αντίστοιχο διαχειριστή πακέτων ή ανατρέξτε στη <a
href="https://www.nginx.com/resources/wiki/start/topics/tutorials/install/"
rel="nofollow noreferrer noopener">σελίδα εγκατάστασης του Nginx</a>.

## Εγκατάσταση του PHP FastCGI

Για το Ubuntu, διαβάστε το <a
href="https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/"
rel="nofollow noreferrer noopener">Παράδειγμα PHP FastCGI</a>.

Για το Gentoo, η PHP θα εκτελείται ως υπηρεσία FastCGI (FPM), επομένως ο διακομιστής Nginx
θα εκτελεί την PHP ως ξεχωριστή διεργασία:

    # echo "dev-lang/php gd gd2 curl simplexml tokenizer dom tidy sqlite xml fpm cgi" >> /etc/portage/package.use
    # emerge php

Οι προεπιλεγμένες ρυθμίσεις του PHP-FPM είναι κατάλληλες για τους περισσότερους διακομιστές. Για ειδικές
διαμορφώσεις, επισκεφθείτε τον
<a href="http://php.net/manual/en/install.fpm.php"
rel="nofollow noreferrer noopener">ιστότοπο του PHP FPM</a>.

## Διαμόρφωση του Nginx

Τα αρχεία διαμόρφωσης του Nginx βρίσκονται στους εξής καταλόγους:

- `/etc/nginx/sites-available/` στο Ubuntu (για ιστότοπους που εκτελούνται σε εκείνη την
  παρουσία του Nginx)
- `/etc/nginx/nginx.conf` στο Gentoo και το Raspbian (Debian βελτιστοποιημένο για
  Raspberry Pi)

Ακολουθεί ένα δείγμα αρχείου διαμόρφωσης του Nginx, *joomla.conf*, το οποίο μπορείτε
να επαναχρησιμοποιήσετε σε όλους τους ιστότοπους με ενεργοποιημένο το Nginx.

    server {
      listen 80;
        server_name YOUR_DOMAIN;
        server_name_in_redirect off;

        access_log /var/log/nginx/localhost.access_log;
        error_log /var/log/nginx/localhost.error_log info;

        root PATH_ON_SERVER;
        index index.php index.html index.htm default.html default.htm;
        # Support Clean (aka Search Engine Friendly) URLs
        location / {
            try_files $uri $uri/ /index.php?$args;
        }

        # add global x-content-type-options header
        add_header X-Content-Type-Options nosniff;

        # deny running scripts inside writable directories
        location ~* /(images|cache|media|logs|tmp)/.*\.(php|pl|py|jsp|asp|sh|cgi)$ {
            return 403;
            error_page 403 /403_error.html;
        }

        location ~ \.php$ {
          fastcgi_pass  127.0.0.1:9000;
          fastcgi_index index.php;
          include fastcgi_params;
          fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
          include /etc/nginx/fastcgi.conf;
        }

        # caching of files
        location ~* \.(ico|pdf|flv)$ {
            expires 1y;
        }

        location ~* \.(js|css|png|jpg|jpeg|gif|swf|xml|txt)$ {
            expires 14d;
        }

    }

Δώστε προσοχή σε μερικά σημεία:

1.  Η παράμετρος *fastcgi_pass* έχει οριστεί σε *127.0.0.1:9000*,
    που αντιστοιχεί στη θύρα στην οποία έχει ρυθμιστεί να ακούει το FPM. Αυτό
    σημαίνει ότι μπορείτε να εκτελείτε τις διεργασίες PHP σε ξεχωριστούς διακομιστές. Στο Gentoo,
    μπορείτε να βρείτε αυτήν τη διαμόρφωση στο αρχείο
    */etc/php/fpm-php5.3/php-fpm.conf/*.
2.  Μην ξεχάσετε να αντικαταστήσετε τα YOUR_DOMAIN και PATH_ON_SERVER παραπάνω, ανάλογα
    με τον τομέα σας και τη διαδρομή του Joomla στον διακομιστή σας.

## Υποστήριξη GZip

Αν χρειάζεστε υποστήριξη συμπίεσης GZip, προσθέστε την ακόλουθη ενότητα στην
ενότητα *http* του κύριου αρχείου διαμόρφωσης του Nginx:

    gzip on;
    gzip_http_version 1.1;
    gzip_comp_level 6;
    gzip_min_length 1100;
    gzip_buffers 4 8k;
    gzip_types text/plain application/xhtml+xml text/css application/xml application/xml+rss text/javascript application/javascript application/x-javascript
    gzip_proxied any;
    gzip_disable "MSIE [1-6]\.";

## Πηγές

- <a href="https://wiki.gentoo.org/wiki/Nginx"
rel="nofollow noreferrer noopener">Nginx στο Gentoo</a>
- <a href="https://kevinworthington.com/nginx-for-windows/"
  rel="nofollow noreferrer noopener">Nginx για Windows</a>
- <a
  href="https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview"
  rel="nofollow noreferrer noopener">Nginx στο Ubuntu</a>
- <a
  href="https://www.debianadmin.com/howto-install-nginx-webserver-in-debian.html"
  rel="nofollow noreferrer noopener">Nginx στο Debian</a>
- <a href="https://www.php.net/manual/en/install.fpm.php"
  rel="nofollow noreferrer noopener">Εγκατάσταση και ρύθμιση παραμέτρων του
  PHP-FPM</a>
- <a
  href="https://docs.nginx.com/nginx/admin-guide/web-server/compression/"
  rel="nofollow noreferrer noopener">Συμπίεση και αποσυμπίεση</a>
- <a href="https://www.nginx.com/blog/creating-nginx-rewrite-rules/"
  rel="nofollow noreferrer noopener">Δημιουργία κανόνων επανεγγραφής NGINX</a>
- <a href="http://nginx.org/en/docs/http/request_processing.html"
  rel="nofollow noreferrer noopener">Πώς επεξεργάζεται ένα αίτημα το Nginx</a>

*Μεταφράστηκε από το openai.com*