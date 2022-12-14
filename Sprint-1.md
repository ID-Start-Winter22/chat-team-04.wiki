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
  - title: Ja & Nein und payload als direkter intent (/ja_start & /nein_start) der NLU überspringt und direkt      an RegexInterpreter gegeben wird 
- weil intent NLU prediction system bypassed = in nlu.yaml ohne examples 

- hat für weitere story nicht funktioniert mit positive negativ deshalb buttons = intents positive/negativ rausgenommen aus Story 