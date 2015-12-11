# 22. September 2015

## Protokoll
* Primäre Aufgabe ist Suche eines passenden Algorithmus zur Animation und Visualisierung von Graphen
* Datensätze werden später durch Herrn Glatz ausgegeben
* Probleme bei bestehender Lösung: da einzelne Frames ist die vorherige Position von Nodes nicht bekannt.
* Annahme Daten/Bilder von 24h Dauer sind im 10 Minuten Rhythmus vorhanden. Die Animation wird erst am Schluss gerendert, dabei werden alle Knoten und Kanten gerendert und nach Interval versteckt/angezeigt.
* Publikations-Suche am besten mittels scholar.google.com und der "zitiert von"-Funktion. Zur Erkennung ob Publikation brauchbar ist folgende Punkte lesen: Abstract -> Introduction -> Contribution -> Conclusion
* Bei früheren Arbeiten war Lizenz ein Problem. Da OSS MIT?
* 1. Hälfte der Arbeit besteht aus lesen und analyse von Literatur, 2. Hälfte aus der Entwicklung eines POCs. Die Evaluation der Arbeit wird durch einen Usability Test gemacht
* Nächste Besprechung am 2.10.2015
* Grundsätzlich alle zwei Woche Treffen, jede andere Woche Status per Mail

# 2. Oktober 2015
## Vorläufige Fragen:
* Ist/Soll Aufwände in Dokumentation? *wie in SE-Arbeit von Peter*
* Vorstellung Dokumentation von Verantwortlichkeiten *wie in SE-Arbeit, bei Algos Person hinschreiben*
* Management Summary *Gleich wie Abstract aber länger (5 Seiten). Ansprechperson: Informatik-Dozent

## Traktanden:
* [X] Offene Fragen beantworten
* [X] Vorgehen besprechen
* [X] Timeline besprechen
* [X] Dokumentstruktur besprechen

## Protokoll
* Usability Test als eine Art Experten-Interview mit Alex/Sabrina ist ok
** Usability Test unkritisch, primär nur Validierung der Ergebnisse
* agil ist schwierig da keine Erfahrung mit der Thema, aber ist ok zum so fortfahren
* Zeitreporting/-tracking wird so gemacht wie im SE-Projekt von Peter (Excel mit Auswertungen)
* Abstract Ansprechgruppe sind Personen ohne Vorwissen zur Arbeit - soll einen Eindruck vermitteln (Umfang: 1 Seite) 
* Management Summary thematisch das selbe wie Abstract aber ausführlicher (Umfang: 5 Seiten). **Ansprechgruppe: Informatik-Dozenten**
* Netzwerk-Daten erhalten. Sind nicht anonymisiert aber Privatsphärenrelevant. Resultate zur Veröffentlichung in Arbeit **müssen anonymisiert** sein -> keine IP!
* FIM mit unterschiedlichen Schwellwerten wurde bereits gemacht -> kein Rohdaten, bereits gemined.
* Script, Docs, Bilder, etc. sind ebenfalls übergeben worden
* Graphen wurden als Hytersis (Schwellwerten) gemacht.

## Tasks
* [X] Senden des Berichts (hinsichtlich Struktur und Gantt) an Herrn Glatz
* [ ] Nächste Besprechung 09.10.2015 um 12:30 Uhr. Am 16.10.2015 Status-Update per Mail, da Herr Glatz verhindert ist.
* [X] Termin-Reservierung von Alex/Sabrina für Usability Test/UX Expertise.

# 09.10.2015
## Fragen
tbd

## Traktanden
* [X] Geplante Abwesenheiten (Robert 23.10. (Firmenweiterbildung), 4.12. (Konferenz))
* [X] Dokumentation Feedback -> Projektmgmt in Anhang, da "Technischer Bericht" stand-alone verlangt wird.
* [X] Auftraggeber
* [X] Algorithmus-Evaluation schwieriger als erwartet, da Mangel an Vorwissen (z.B. Constraints)
* [X] Die Algorithmen betreffen Konstruktion von Graphen, z.T. 100 Iterationen -> nicht machbar bei jeder Veränderung. Daher beschriebenes Vorgehen von E. Glatz (show/hide). Algorithmen behandeln Animation/Veränderung nicht, daher schwer evaluierbar.

## Protokoll
- Bei Abwesenheiten Besprechungen nur zu Zweit (keine virtuelle Teilnahme)
- Infos: Wer hat wieviel gearbeitet, wie konnte Planung eingehalten werden und falls Nicht-Einhaltung; warum? Soll/Ist-Auswertung. Projekt-Rückblick ist enorm wichtig (mit Begründungen warum gibt es Soll/Ist-Differenzen). 
- Grobste Zeitabstufung: Meilenstein.
- Auftraggeber kann in der Dok-Vorlage weg gelassen werden
- Schwierigkeiten bei Algorithmus-Evaluation wurden diskutiert. Es muss (sehr) früh abgewogen werden, ob sich der zeitliche Aufwand für das Paper lohnt, dafür ist das hierarchische Lesen enorm wichtig (Abstract -> Intro -> Conclusion). Anhand der Eigenschaften/Requirements und des Abstracts soll schon entschieden werden, ob der Algoritmus weiter verfolgt wird.
- Grundsätzlich fallen alle Graph Layout Algorithmen weg, die nicht für die Animation ausgelegt sind. **Als (neuer) Startpunkt für die Recherche kann das Paper «[Online hierarchical graph drawing](http://link.springer.com/chapter/10.1007/3-540-45848-4_19)» gewählt werden - von da aus via Related Works.**
- **Die Aufgabenstellung ist dahingehend modifizierbar, dass beim Finden eines Algorithmus mit Code-Beispielen mittels Research Code die Machbarkeit gezeigt werden kann.** Knackpunkt dabei ist, dass bei Nicht-Eignung des Algorithmus sehr viel Zeit verbraucht wird für die Erkenntnis "ist nicht machbar". Ein besserer Output ist "geht schon, ist aber nicht optimal". Mit einem solchen Ergebnis kann man weiterfahren, **es muss aber zwingend so dokumentiert werden.**
- Man muss auf etwas *gutes* aufbauen. Ob etwas *gut* ist, ist daran zu erkennen wie gut es dokumentiert und recherchiert ist.
- Die inkrementelle Forschung ist wie eine Suche im Halbdunkeln, man hat nur eine schemenhafte Vorstellung des Ergebnisses
- **Requirements müssen definiert werden**

## Tasks

# 23. Oktober 2015

## Protokoll
- Mit Dynagraph wird nicht weitergearbeitet, da wir keine Hierarchie in unseren Daten haben
- Das Force-Layout hat mit folgenden Überlegungen einiges an Potential:
  * das Gewicht der Knoten muss variabel sein, damit sich grössere Knoten langsamer verschieben als kleinere
  * Knoten müssen wieder an der selben Stelle auftreten, wo sie schon waren (vor dem Ausblenden)
  * eine Möglichkeit wäre auch Knoten nicht auszublenden sondern nur sehr klein werden zu lassen, wenn sie später nochmals vorkommen sollen

- Graph muss ca. 50 Knoten vernünftig darstellen können.

Weiteres Vorgehen:
- Zeitplan überarbeiten => und an Herr Glatz schicken
- Einfachen Force-Layout, für welchen es beretis Code gibt, verwenden und anpassen
- zu Beginn einfache Szenarien (Testdaten) verwenden und später ausbauen


# 30. Oktober 2015
## Traktanden
- [X] Meilenstein-Planung
- [X] DOT - JSON Datenkonvertierung
- [X] Generierung Zeitachse aus Demo-Daten
- [X] Besprechung Issues mit D3.js
- [X] Terminologie
- [X] Abgabe nächste Woche Zwischenstand für Review/Feedback?

## Protokoll
- Die vorgeschlagene Planung mit dem Auslassen der Technologie-Evaluation aufgrund getroffener Entscheidungen ist so in Ordnung
- Die chronologischen Daten sind in verschiedene Files aufgesplittet. Erkennbar ist das Interval im Dateinamen (`YYYYmmdd.HHiiss`)
- Exkurs zu Bericht: Abstract und Management Summary sind quasi Interesse-fänger. Die Introduction beschreibt Voraussetzungen. Der Bericht enthält dann Ideen, Prinzipien und Entscheide.
- Wichtig bei der Dokumentation ist das Festhalten der Grundfunktion- und Idee von D3.js und des Proof of Concepts
- Im Bericht muss keine Detail/Code-Dokumentation vorhanden sein - wichtiger sind Entscheide und Ausnahmen (wieso X anstatt wie üblich Y)
- in der Praxis sind Projekt-Kommunikation und -Dokumentation entscheidend. Ohne diese zwei Faktoren, funktioniert nichts.
- Bei Force Layout soll geprüft werden, ob die Grösse eines Knoten dessen Abstossungskraft (negative Anziehung) beeinflussen kann
- Das Problem von Kanten-Überschneidungen muss gelöst werden. Allenfalls kann es Probleme mit initial versteckten Subgraphen geben
- Initiale Knoten-Verteilung mit dem Force Layout von D3 ist suboptimal. Muss besser gehen -> Research
- Sollen Knoten im Graphen eingeordnet/platziert werden obwohl sie nicht existieren? Muss evaluiert und experimentiert werden
- Experimente von Vorarbeiten und Evaluation müssen in Bericht einfliessen
- Zwischenschritte und Entwicklungsprozesse sind auch Teil der Arbeit
- Nächstes Treffen in 14 Tagen (13. November 2015, 12:00 Uhr in der Cafeteria), Bewertungskriterien als Traktande
- Bewertungen haben fünf Krtierien: Organisation, Bericht, Analyse, Entwurf und Umsetzung
- *Analyse* ist die Identifikation und Beschreibung von Problemen, inklusive was für Lösungen gibt es bereits und was fehlt
-- beispielsweise das Problem der Überschneidung von Knoten. Das Problem Statement ist es, eine Lösung ohne Überschneidungen zu finden
-- Übergeordnetes Ziel ist es, eine schöne Animation zu erreichen. Es gibt aber diverse Problemfelder
-- Bei zu vielen Problemfeldern kann aufgrund Zeitmangels der Fokus auf einzelne Probleme gelegt werden
- *Entwurf* ist die Ideenentwicklung für gute Lösungen
- *Umsetzung* ist die Umsetzung und die Bewertung der eigenen Lösung. Der Research Code hat bei dieser Arbeit ebenfalls hohen Stellenwert. Bewertet wird auch die eigene Meinungsbildung der entwickelten Lösung.

# 13. November 2015
## Traktanden
- [X] Bewertungsbogen
- [ ] ~~Zwischenstand Bericht~~

## Protokoll
* Peter demonstriert Verkleinerung der Nodes als Alternative zum Verstecken der NOdes
* Erneute Kritik an Überschneidungen und Kollisionen. Leider wurde noch keine valable Lösung gefunden.
* Frage an Herr Glatz bzgl. Zitierung bei Zusammenfassung von Papern. Hier soll in einem Einführungstext die Referenz gezeigt werden.
* Zitate in der Dokumentation sollen im IEEE-Stil eingepflegt werden
* Projekt-Methodik gehört in den technischen Bericht
* Besprechung Bewertung:
** Analyse: wurden Probleme und schwierige Punkte erkannt? Was ist die Ausgangssituation, was ist das exakte Problem? Wichtig: Identifikation der wesentlichen Probleme
** Entwurf: Was wurde herausgefunden? Wichtig ist die Lösungsfindung. Evaluation und eigene Ideen, ausserdem Originalität der Lösung.
** Realisierung: Wichtig ist die Erstellung eines guten Konzepts, Proof Of Concept. Welche Probleme wurden mit dem POC gelöst? In welche Richtung muss weiter gearbeitet werden?

# 20. November 2015
## Protokoll
# Protokoll
- Überschrift Technischer Bericht ist keine Vorgabe per-se
- Technischer Bericht bezieht sich auf die Art des Berichts
- Keine Präferenzen bzgl. Linksbündig, **Blocksatz**. Blocksatz mit automatischer Silbentrennung und gute Font. Silbentrennung im Notfall händisch machen (zur Layout-Verbesserung).
- Peter zeigt und erklärt verschiedene Varianten der Kollisionsdetektion
- Robert zeigt Sortierungsbeispiele der Nodes
- Eine Möglichkeit ist Berechnung von Überschneidungen, algorithmisch -> mehrere Iterationen
- Denkbar wären einheitliche Vertices mit unterschiedlichen Farben
- Peter will User-controlled Ablaufgeschwindigkeitssteuerung
- Dokumentation der Problemen inkl. Lösungsfindung
- Schwierigkeit Identifikation Probleme, muss Lösungen geben sonst gäbe es keine gute Graphenlayouts
- Herr Glatz sagt es ist zwar zu spät, aber wäre besser gewesen auf basierende Algos zu setzen. Graph-Layout garantiert nicht niedrige Überschneidungszahl
- Sagt ist klar, dass Sortierung der Knoten einen Einfluss hat
- Peter will initiale Positionierung mit geben
- Wir sollen Knoten händisch einsetzen, und den Rest hinzufügen -> Finden einer Heuristik
- Herr Glatz empfiehlt Frequenzen händisch (geschickt platzieren). Einzelne Attribute als Äste platzieren, multi-Attribute geschickt in die Mitte. Überschneidungen sind nicht verboten, sondern Reduzierung ist anzustreben.
- Sieht kniffliges Problem bei Bewertung der Arbeit. Kreativität bei Lösungsfindung
- Experimentierumgebung mit Plugin-Schnittstelle für Algorithmus
- Beobachtung aus Verfahren dokumentieren und Schlussfolgerungen ableiten
- In der Gruppe diskutierte Ansätze dokumentieren
- Definition des Arbeitsresultat, muss dokumentiert sein

# 27. November 2015
## Traktanden
Ausgefallen aufgrund von Krankheit Prof. Glatz

# 4. Dezember 2015
## Traktanden
- [x] Als dokumentierte Algorithmen müssen der bereits dokumentierte, das Verkleinern der Nodes und die beiden in Arbeit reichen.
- [x] Das Feedback zur Arbeit klingt grundsätzlich positiv, ist das so?
- [x] Verlängerung ist für uns grundsätzlich okay, aber was bedeutet "inoffiziell" genau? Wenn Doku-Abgabe am 18.12. ist, lohnt sich dann Verlängerung überhaupt?

## Protokoll
- das Feedback von Herr Glatz ist grundsätzlich positiv
- die Abgabe der Arbeit auf CD ist neu und Herr Glatz wusste bis anhin nichts davon

- aufgrund der gewährten inoffiziellen Zeitverlängerung wird die Abgabe folgendermassen statt finden:
  - alle geforderten Unterlagen, wie CD, Bericht, ... werden ordnungsgemäss abgegeben (obwohl die Endfassung noch nicht fertig ist)
  - das Abstract wird ebenfalls erfasst
  - die Arbeit wird als geheim eingestuft, damit niemand die unfertige Version zu gesicht bekommt
  - nach der definitiven Abgabe wird Herr Glatz alle Kopieen in der Ablage durch die finale Version austauschen
  - Herr Glatz wird die erste Abgabe bei der Bewertung nicht berücksichtigen

- vor dem 18. Dezember wird primär an den Experimenten weitergearbeitet, um das Abstract möglichst bei der ersten Abgabe in der finalen Version veröffentlichen zu können

- in der Verlängerungszeit wird dann die Dokumentation für die definitive Abgabe fertig gestellt
- das Experiment, bei welchem die Attribute in der Mitte angeordnet werden, wurde besprochen
  - ein einfaches, aber gutes Layout mit Potential
- Verbesserungen:
  - Platz sparen:
    - Attribute mit nur einem Link nicht in die Mitte => oberhalb / unterhalb der Frequencies eine neue Zeile mit Attributen einbauen
	- Attribute nur so breit, wie der Tex es erfordert
	- Text der Attribute auf zwei Zeilen aufteilen
  - Frequencis: grössere Schrift, kleinerer Radius, Prozentwert weniger Stellen
  
- Das zweite Experiment wird im nächsten Meeting besprochen  
  
- Für eine Erfolgreiche Arbeit müssen zu den bereits bestehenden Experimenten noch ein bis zwei zusätzliche Experimente durchgeführt werden
  => das bedeutet nicht, dass ein komplett neuer Algorithmus entwickelt werden muss, die oben genannten Änderungen zählen auch als Experiment
  
- nächstes Meeting am 11. Dezember

# 11. Dezember 2015
## Traktanden
- [X] wann, wo, und wie (post oder persönlich) soll die Arbeit abgegeben werden? -> am **5.1.2016** persönlich oder ins Fach
- [X] wie viele ausgedruckte Exemplare des Technischen Berichtes müssen angefertigt werden?
- [X] reicht es, wenn das A0-Poster nach dem 18.12 abgegeben wird? -> PDF per E-Mail bis 5.1.2016 oder besser schon vorher
- [X] ist es ok, wenn die aktuelle Version des Berichts (unbearbeitet seit letzter kontrolle) auf der CD ist? Ja -> **vertraulich!**
- [X] CD wird als vertraulich gekennzeichnet, damit der unfertige Inhalt nicht auf eprints publiziert wird.
- [X] Abstract bis am 15.12.2015 erfasst (für Betreuer zur Kontrolle freigegeben)

## Protokoll
* Peter erklärt Experiment mit “Single Nodes” nicht in der Mitte
* Beschreibung der Varianten und deren Problemen
* Herr Glatz sagt nicht perfekte Lösung ist ein Schönheitsfehler, einfach Beispiele auswählen bei denen das klappt. Ziel ist es Idee zu erproben und es ist klar, dass es nicht alles beherrscht und lebt damit.
* Passt aber so
* Big Data Challenge, kennt Ziel nicht nur Meta-Ziel
* Data Filtering noch offen - was ist trivial, was wichtig?
* Kombination/Relation ist wichtig in Visualisierung
* Ziel: Auffälligkeit in Netzwerkverkehr erkennen! -> als Beispiel
* Findet 90°-Wende gut - fast schon begeistert haha
* Interaktivität im Graphen zum “Abwählen” von uninteressanten Attribute/Subgraphen

* Mit Testdaten spielen für “interessantes” Resultat

## 18. Dezember 2015
## Traktanden