**Primul pas**
* Trimiteți contul de gitHub pe mail (ccucu@uab.ro) sau pe Teams, să vă adaug în echipă (veți primi invitație, trebuie să dați accept).

**După ce ați ajuns în echipa de pe github**
* faceți un fork al repository-ului principal (buton Fork, dreapta sus)


**Pregătire sistem, aveți nevoie de:**
* php 8.1 cu o serie de pachete  Ctype, iconv, PCRE, Session, SimpleXML, and Tokenizer (de obicei vin instalate); [la php trebuie să aveți și php-cli (command line interface); verificați scriind în terminal php -v]
* Composer (manager de pachete php): https://getcomposer.org/download/
* aplicația de terminal Symfony CLI (care permite să rulăm diferite comenzi). https://symfony.com/download
Atenție! Nu faceți proiect nou cu Symfony CLI, trebuie „clonat” cel de pe github.
* git (rulabil în linie de comandă)

**Pregătirea proiectului pentru lucru**
* Intrați în folderul unde vreți să aveți proiectul creat (în terminal) și rulați `git clone URL`, unde URL este URL-ul repository-ului principal (se poate și cu cel din fork, dar preferabil cel principal)
* Dacă se clonează (ar trebui să apară mesaj de confirmare), intrați în folderul cu proiectul și: 
  * executați `symfony check:requirements` : urmăriți să vedeți dacă spune că lipsesc ceva pachete sau php. dacă spune doar de "vendor" (librării externe, e ok, le instalăm la pasul următor)
  * executați `php composer.phar install` sau `composer install` (în foloderul) proiectului, să instalăm libăriile externe. Dacă ați pus composer în path și e recunoscut ca program de sistem, se poate lansa a doua; altfel trebuie lansată prima (vedeți unde e composer.phar, că poate trebuie scris php cale/spre/composer.phar install)
  * executați din nou `symfony check:requirements` să vedem că sistemul e pregătit (instalați pachete dacă mai lipsesc)
  * când e totul ok, rulați `symfony server:start` și apoi copiați în browser adresa indicată (ar trebui să deschidă o pagină cu Symfony)
