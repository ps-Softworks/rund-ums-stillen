# rund-ums-stillen.de

Statische Website für die Stillberatung von Inna Singer (GitHub Pages).

## Offene Platzhalter (gelb markiert auf der Seite)
- Fotos: `assets/img/inna.jpg` (Kreis im Hero) und `assets/img/inna-portrait.jpg` – im HTML auskommentierte `<img>`-Zeilen aktivieren
- Stillberatung: Einzugsgebiet der Hausbesuche
- Impressum (auf der Seite nicht mehr markiert): Anschrift, USt-IdNr. oder Hinweis auf Kleinunternehmerregelung (§ 19 UStG)
- Datenschutz (auf der Seite nicht mehr markiert): Anschrift, Details und Rechtsgrundlage zum Hosting, Versandweg des Formulars
- Impressum und Datenschutz danach prüfen lassen
- Nächster Workshop-Termin: große Terminkarte (`event-next`) im Abschnitt `#termine` wieder einsetzen (Vorlage in der Git-Historie, Commit 07aa01c)
- Formular: `data-endpoint` in `index.html` auf einen Formular-Dienst setzen (z. B. Formspree), sonst öffnet sich das E-Mail-Programm

## Design
Leitidee „rund ums“: der Stillkreis mit den sechs Themen. Hell = Milchweiß/Nachtblau, Dunkel = Nachtlicht.
Rundschrift (`ui-rounded`, Fallback Nunito lokal), Systemschrift für Text. Keine externen Dienste, keine Cookies.

## Suchmaschinen
Titel, Beschreibung, Vorschau beim Teilen (`assets/img/vorschau.jpg`) und die Angaben für Google (JSON-LD) stehen im `<head>` der `index.html`; dazu `robots.txt` und `sitemap.xml`.
Ändern sich Preis, Telefon, Region oder Themen, dort mit ändern. Offen: Anmeldung bei der Google Search Console und Google-Unternehmensprofil (braucht Innas Google-Konto).

## Cache
Nach Änderungen an CSS/JS die Versionsnummer `?v=…` in den HTML-Dateien erhöhen, sonst zeigen Browser die alte Fassung.
