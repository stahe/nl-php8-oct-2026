# Inleiding tot PHP 8 aan de hand van voorbeelden

📖 **Lees de tutorial: [https://stahe.github.io/nl-php8-oct-2026/](https://stahe.github.io/nl-php8-oct-2026/)**

Deze cursus leert u de taal [PHP](https://www.php.net) 8.5 **aan de hand van voorbeelden**: meer dan 300 PHP-bestanden, regel voor regel toegelicht, met hun uitvoerresultaten erbij. Hij begint met de basis van de taal en gaat door tot webservices en een MVC-webapplicatie.

Dit is een herschrijving voor PHP 8 van de cursus [Inleiding tot PHP 7 aan de hand van voorbeelden](https://stahe.github.io/nl-php7-juillet-2019/) (2019): dezelfde opzet, dezelfde voorbeelden, dezelfde rode draad, maar met actuele code. Tussen PHP 7 en PHP 8.5 zijn veel functies **verouderd** geraakt: de code in deze cursus gebruikt er **geen enkele** van. Alle scripts zijn uitgevoerd met PHP 8.5, geconfigureerd om alles te melden (`error_reporting = E_ALL`): in hun uitvoer verschijnen geen `Deprecated`-meldingen.

| Cursus PHP 7 (2019) | Cursus PHP 8 (2026) |
|---|---|
| PHP 7.3 | PHP 8.5 |
| NetBeans | VS Code + PHP Intelephense |
| Codeception | PHPUnit 12 |
| Postman | curl |
| SwiftMailer, hMailServer | Symfony Mailer, Mailpit |
| `imap_*`-functies (verwijderd uit de PHP-kern in 8.4) | POP3/IMAP-clients geschreven met sockets |
| dynamische properties, getters/setters | getypeerde properties, `readonly`, constructor property promotion |
| `switch`, klassenconstanten | `match`, enumeraties (`enum`) |
| `PDO::MYSQL_ATTR_*` (verouderd in 8.5) | `PDO::connect()`, `Pdo\Mysql`, `Pdo\Pgsql` |
| `deny from all` (Apache 2.2) | een directory `public/` en `Require all denied` (Apache 2.4) |

## Opzet van de cursus

| Hoofdstuk | Inhoud |
|---|---|
| Installatie | Laragon 8 (PHP 8.5, Apache, MySQL, PostgreSQL, Redis), VS Code, Composer |
| Basis van PHP | variabelen, strikte typering, arrays, strings, functies (benoemde argumenten, `match`, arrow-functies, de pipe-operator `\|>` van PHP 8.5), tekstbestanden, JSON |
| Klassen, interfaces | getypeerde attributen, constructor promotion, `readonly`, property hooks en asymmetrische zichtbaarheid (PHP 8.4), enumeraties, `#[\Override]`, `clone` met wijzigingen (PHP 8.5), intersectietypen |
| Exceptions en fouten | de hiërarchie van `Throwable` in PHP 8, waarschuwingen van PHP 7 omgezet in exceptions |
| Traits, gelaagde applicaties | hergebruik van code; architectuur [DAO] / [bedrijfslogica] / [console] |
| Testen | PHPUnit 12: data providers via attributen, verwachte exceptions |
| Databases | PDO met MySQL 8 en PostgreSQL: prepared statements, transacties |
| Netwerkfuncties | TCP, HTTP, SMTP, POP3, IMAP, geïmplementeerd met sockets en daarna met bibliotheken |
| Webservices | dynamische pagina's, JSON, GET/POST-parameters, sessies, authenticatie, HTTPS |
| XML | SimpleXML en de nieuwe API `Dom\XMLDocument` in PHP 8.4 |

## De rode draad: een calculator voor inkomstenbelasting in 13 versies

Gedurende de hele cursus bouwen we, versie na versie, een **calculator voor inkomstenbelasting**:

- **versies 1 en 2**: een script, functies, tekstbestanden en JSON;
- **versie 3**: klassen; **versie 4**: een gelaagde architectuur, getest met PHPUnit;
- **versies 5 tot en met 7**: belastinggegevens in een MySQL-database, daarna in PostgreSQL, daarna in een van beide;
- **versies 8 tot en met 11**: een webservice en zijn consoleclient: authenticatie, sessies, logging, e-mailmeldingen aan de beheerder bij fouten, Redis-cache, antwoorden in JSON en daarna in XML;
- **versie 12**: een **MVC**-webapplicatie die antwoorden geeft in JSON, XML of HTML (Bootstrap 5), met een consoleclient voor de JSON-service;
- **Versie 13**: beveiliging van de applicatiebestanden (alleen de map `public/` is zichtbaar vanaf het web).



## Technologieën

PHP 8.5 · Apache 2.4 · MySQL 8.4 · PostgreSQL · Redis · Composer · PHPUnit 12 · Symfony HttpFoundation 8 · Symfony HttpClient 8 · Symfony Mailer 8 · Predis 3 · zbateson/mail-mime-parser 3 · Mailpit · Bootstrap 5 · Laragon 8 · VS Code

## Vereisten

- Eerdere programmeerervaring in een willekeurige taal.
- Windows en [Laragon](https://laragon.org) 8 (met PHP 8.5, Apache, MySQL, PostgreSQL, Redis en Composer), [VS Code](https://code.visualstudio.com) en zijn PHP IntelliSense-extensie. Installatie-instructies staan aan het begin van de cursus.

## Auteur

Deze cursus en de bijbehorende code zijn geschreven door **Claude**, de AI van [Anthropic](https://www.anthropic.com) (oktober 2026), in opdracht van **Serge Tahé**, op basis van zijn PHP 7-cursus uit 2019.
