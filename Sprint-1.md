# erste Ideen Sprint 1 Implementierung 

- alternativer Weg bei Begrüßung (wenn man keine Erklärung möchte)
- Storyline weiter implementieren 
- wie Personalities einbauen (z.B. als entities speichern, action dafür programmieren)
- Verzweigung Personalities -> verschiedene Fragen für verschiedene Personalities abspeichern 

# Dokumentation der Issues 

## Issue #1
- alle MVG Dateien entfernt
- SH Dateien hinzugefügt

## Issue #2
- Intents Positive und Negative hinzugefügt mit Inhalten, wie Ja, Ja bitte, Na Logo, Nein, Nö, Nein danke,...
- In 2 Stories gepackt und gemerkt, dass der Bot damit nicht klarkommt und oft in die falsche Story gerät
- deswegen mit Buttons gelöst -> siehe Issue #3

## Issue #3 
- utter_erklärung start Buttons hinzufügen
- um Fragen von Bot zu starten -> Buttons Ja / Nein hinzugefügt 
- Buttons implementiert wie in rasa dokumentiert, 
  - title: Ja & Nein und payload als direkter intent (/ja_start & /nein_start) der NLU überspringt und direkt an RegexInterpreter gegeben wird 
- weil intent NLU prediction system bypassed = in nlu.yaml ohne examples 
- hat für weitere story nicht funktioniert mit positive negativ deshalb buttons = intents positive/negativ rausgenommen aus Story 

## Issue #4
- alle Möglichen Persönlichkeitstypen in intens my_personality_type_is hinzugefügt die es auf der Website 16personalities gibt

## Issue #5
- Story bis Abfrage ob man 16personalities test kennt implemetiert 
- Abfrage ob man 16 pers kennt mit buttons implementiert & Slot für personality zum speichern geschrieben (action_store_personality)
  - neue intents, stories & custom action
    - custom action: action_store_personality extracted slot personality_type 
    - slot personality_type: in domain.yaml neue entitity und slot
    - intent my_personality_type_is: in nlu.yaml intent mit examples für verschiedene Persönlichkeitstypen
    - in stories nach intent my_personality_is kommt nun action_store_personality

## Issue #6
- Hintergundbild für die Seite implementiert (Nur testbild, kein finales design)
- Bild ist noch nicht im Vollbild
## Issue #7
- Neuen Storypath hinzugefügt, wenn Nutzer den NoIDontKnow button drücken
-Neuen Dialog in Domain.yaml hinzugefügt

## Issue #8
- Unsere Website mit HTML und einer neuen CSS Datei bearbeitet
- Header mit Schriftlogo hinzugefügt
- "Lass uns Chatten" svg hinzugefügt, damit User weiß, dass man dort chatten kann
- Einleitungstext implementiert
- Hintergrundfarbe geändert

## Issue #9 
- Storypath kein_test machen wenn man 16pers test nicht machen will (nachdem man Button no_iDontKnow geglickt hat wenn man 16pers nicht kennt)
- wenn intent kein_test dann in domain.yaml response utter_ eingefügt, die User sagt dass Test übersprungen wird und direkt mit Fragen begonnen wird 

## Issue #10 
- action_store_personality implementiert sodass slot personality gespeichert wird (mit examples in nlu für alle typen und slot als speicherstelle)
- personality_type wird user zurückgegeben als test, implemntiert mit dispatcher in custom action als utter_message und {}.format(personalty_type) sodass es für jeden User personalisiert ist 
 
## Issue #11
- durch die langen strings wie z.B: "INTJ-T" und da dadurch viel viel mehr Individualisierungsarbeit gemacht werden müsste, haben wir uns entschieden die Strings nur auf die zentralen Buchstaben zu kürzen "Index[0:3]" 
- so entstehen nur 16 Persönlichkeitstypen und nicht 47

## Issue #12
- der Syntax von my_personality_is wurde korrigiert

## Issue #13
- action_yourTypeIs angepasst 
- action_store_personality & **action_your_type_is** mit dispatcher custom message für slot personality_type für jeden möglichen slot 
- mit if / else schleife für alle möglichen slots = custom responses
- in story nach intent my_personality_type_is → nach action_store_type auch **action_your_type_is** 

## Issue #14 
- custom action für erste Frage nach Farbe angelegt
- cust action um den Farb-slot zu speichern angelegt

## Issue #15
- dispatcher der frage nach kunststilen stellt in action_store_style 
- cust. action für kunst stile (action_store_style) & random generator für buttons mit 3 stilen die sich bei jeder abfrage ändern
- Implementierung mit Liste aller Kunststile und random-Modul dass 3 samples aus Liste nimmt & diese in Variablen schreibt 
- Variablen werden als title und payload von Buttons gesetzt 
- für intent der Buttons: in nlu.yaml einen einzigen Intent "Style_one" mit allen Stilen der Liste angegeben 
- außerdem wird in diesen intents auch wieder der slot für art_style belegt 
- in action_store_style ist dann der gewählte Kunststil gespeichert 



