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
* Dacă se clonează (ar trebui să apară mesaj de confirmare), intrați în folderul cu proiectul și executați 
* * symfony check:requirements