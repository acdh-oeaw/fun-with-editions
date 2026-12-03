# [Mahler Online](https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/index.html)

## Feedback Peter

### allgemein

super schöne Seite, super viele Inhalte! Jammern auf sehr hohem Niveau!

### wo sind die Daten?

> eine neue Plattform zu digitalen Forschungsdaten und -ergebnissen [Projektbeschreibung](https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/about.html)

### how to quote

* fehlt auf Startseite
* sehr schön auf [Brief-Detail](https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/C-002142.html), besser noch mit link zu der Seite

### easy a11y things

* leere Überschrift im footer `<h6 class="d-none d-md-block pb-2">&nbsp;</h6>`
* missing `<html lang>`
* manchmal fehlt eine `<h1>`, z.B. bei [Tonträgersuche](https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/discography-search.html)

### navigation

* nicht alle Einstiegspunkte der Landing-Page finden sich im Nav-Menü?, z.B. Diskographie
* nested drop-down lists angeblich nicht gut

### missing conent

* Aufführung [gefunden](https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/performances-search.html?mahler-performances%5BrefinementList%5D%5Bensembles%5D%5B0%5D=Chor%20des%20Wiener%20Volksbildungshauses) -> klick auf link zur Detail View -> [empty tab](https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/GMW_030.html#performances)

## Martin

(sorry, derzeit sehr unsortiert, vielleicht wird das noch was)

* Auf der Startseite ist: <https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/performances-search.html> verlinkt, aber irgendwie gelingt mir das nicht über das Menü
* Warum keine zugängliche Personenliste? Und andere Entitäten?
* <https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/GMW_011.html#genesis> hier sind unterschiedliche Schriftgrößen beim Text "Achtung: Die Werkgenese zu diesem Datensatz wurde noch nicht freigeschaltet. Eine Liste der Aktualisierungen finden Sie unter Aktuelles" wenn man auf "Entstehung" und "Quellen" geht
* Warum hier kein Vorname, sondern "Frau": <https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/C-000685.html> wenn die Mutter von Anna von Mildenburg Vorname hat? <https://bahr.univie.ac.at/sites/all/stammbaum/languages/de/persons/Person_40879614.html>
* Heißt der Menüpunkt "Forschung" nicht, dass alles andere keine "Forschung" ist? Wie ist der qualitative Unterschied zu benennen, was Forschung und was Projekt ist?
* <https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/CE-00028.html> warum sind die Belege für Aufführungen im Kalender als Buttons und nicht bei der Ereignisseite? Ich würde es evtl. aus dem Kalender entfernen, da ist als Information für mich überflüssig. Dafür wäre eine Aufstellung, welche Quelle wie viele Einträge hält, vielleicht interessant?
* Ich würde die Quellen auch anders sortieren. Während Belege in Tageszeitungen für die Forschung wichtig sein können, sind Sekundärbelege eher für die Edition von Interesse. Also würde ich vielleicht so etwas wie chronologische Sortierung der Belege machen – dann stehen die Tageszeitungen immer vorne
* Kalender Startjahr 1900
* Brief / Korrespondenzstücke

## Fernando

### Warnhinweise

* Warnhinweise wie `Achtung: Da bisher nicht alle Datensätze freigeschaltet wurden …` haben mir sehr gut gefallen, da es für Nutzer nicht immer selbstverständlich ist, dass es sich um Work in Progress handelt.

### Bugs

* ~~Leerer Bulletpoint: <https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/GMW_037.html#performances>~~
* Bild wird nicht vollständig dargestellt: <https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/works-introduction.html>

### Verschiedenes

* Footer: altes ACDH-Logo.
* ~~Team: Abstand zwischen der schließenden Klammer und der folgenden Zahl `(+43 1)5`. https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/team.html~~
* Registerkartei: Bei mehrsprachigen Werten wäre ein Trennzeichen zwischen den Übersetzungen sinnvoll, z. B. `Geburtsort Kalischt | Kalište`. https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/P-00475.html
* performances-about: Uneinheitliche Begriffe, bzw. Deutsch im Fließtext und Englisch in der Liste (`Kooperationspartner*innen` vs. `Cooperating Partners`). https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/performances-about.html
* Werk → Literatur & Zitation: Bei leeren Abschnitten könnte die Seite vielleicht besser aussehen, wenn keine Überschrift angezeigt würde, z. B. bei Literatur: <https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/GMW_002.html#literatur>

## Timo

* <https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/conductingEvents-about.html> returns 404 (perhaps mark link as inactive?)
* in the letter search, if I click "Weitere" below "Empfänger" in the left-hand column, the pop-up opens; if I then click "M", I get the correct recipient names; if I then click on any of them, the correct letters get selected in the background, BUT I get taken back to the "Alle" tap of the pop-up, which seems unwarranted to me as a user - instead I feel this should wait for me to do navigate either back to "Alle" or close the pop-up
* a11y problems for keyboard users: drop-down menu under "Forschung" on start page cannot be navigated via the keyboard, the focus gets stuck on "Aktuelles"
* **audio player on start page is great**: accessibility for visually impaired users (I didn't use a screen reader, but looked at the aria labels) includes announcing things like position "1:23 von 7:18" and "57 Prozent" volume; PLUS: on my Android device, I get a state-of-the-art sound player on my lock screen!

## Angelika

* ich würde gerne direkt zum Digitalisat kommen bzw. auf <https://www.digital.wienbibliothek.at/urn/urn:nbn:at:AT-WBR-1142097> und mich nicht mehrfach klicken [Mahler-Seite](https://acdh-ch.pages.oeaw.ac.at/muwi/mahler-mei/mahler-wv-static/C-000448.html) und dann auf <https://search.wienbibliothek.at/primo-explore/fulldisplay?docid=WBR_alma2191826570004516&context=L&adaptor=Local%20Search%20Engine&vid=WBR&lang=de_DE&search_scope=default_scope&tab=gesamtbestand&query=addsrcrid,exact,AC16020336> und jeweils den Link suchen. Via IIIF-einbinden?
* Alice Verti steht 2x, 1x bei IBK, 1x bei ehemaligen MAs
* Font: Antiga wirkt mir sehr schmal, besonders lange Namen sind schlecht lesbar zb. Internationale Gusti Mahler Gesellschaft / KUG; vielleicht eine ruhigere Serifenschrift für ZWischenüberschriften wählen?
