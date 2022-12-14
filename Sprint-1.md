# erste Ideen Sprint 1 Implementierung 

- alternativer Weg bei Begrüßung (wenn man keine Erklärung möchte)
- Storyline weiter implementieren 
- wie Personalities einbauen (z.B. als entities speichern, action dafür programmieren)
- Verzweigung Personalities -> verschiedene Fragen für verschiedene Personalities abspeichern 

# Dokumentation der Issues 

## Issue #1
"Hier Erklärung hinschreiben"

## Issue #2

## Issue #3 
- utter_erklärung start Buttons hinzufügen
- um Fragen von Bot zu starten -> Buttons Ja / Nein hinzugefügt 
- Buttons implementiert wie in rasa dokumentiert, 
  - title: Ja & Nein und payload als direkter intent (/ja_start & /nein_start) der NLU überspringt und direkt an RegexInterpreter gegeben wird 
- weil intent NLU prediction system bypassed = in nlu.yaml ohne examples 
- hat für weitere story nicht funktioniert mit positive negativ deshalb buttons = intents positive/negativ rausgenommen aus Story 

## Issue #4

## Issue # 5
- Story bis Abfrage ob man 16personalities test kennt implemetiert 
- Abfrage ob man 16 pers kennt mit buttons implementiert & Slot für personality zum speichern geschrieben (action_store_personality)
  - neue intents, stories & custom action
    - custom action: action_store_personality extracted slot personality_type 
    - slot personality_type: in domain.yaml neue entitity und slot
    - intent my_personality_type_is: in nlu.yaml intent mit examples für verschiedene Persönlichkeitstypen
    - in stories nach intent my_personality_is kommt nun action_store_personality
   
