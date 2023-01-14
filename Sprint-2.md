# erste Ideen Sprint 2 Implementierungen 
- für slots color, personality_type und art_style : jeweils personalisierte Prompts schreiben 
- Prompts implementieren mit mehreren Listen für mögliche slots -> 
- Buttons bei store_form_choice mit Bildern umsetzen 
- HTML / Website Hintergund gestalten 
- Verbessern Dialoge Verständlichkeit/ mehr Fehlervermeidung 
- Verhalten bei Fehlern User: NLU Fallback implementieren (siehe rasa docs)

# Dokumentation der Issues 

## Issue # 16 S

## Issue # 37 S

## Issue # 39 A
- in Rasa Forum nachgelesen, keine Implementationsmöglichekeit mit kombinierten Buttons und Bildern gefunden die bei Rasa Web funktionieren
- Alternative gefunden: Emojis statt Bildern = in Buttons bei responses eingsetzt
- bisherige Struktur sonst einfach beibehalten (keine custom action gemacht)
## Issue # 40 A
- in Rasa Forum nachgelesen, keine Implementationsmöglichekeit mit kombinierten Buttons und Bildern gefunden die bei Rasa Web funktionieren
- Einigung auf keine Bilderm, dafür unpopuläre Stile entfernt, sodass Bilder überflüssig geworden sind 
## Issue # 41 Y

## Issue # 42 A
- (eigentlich geplant, aber Zeitmangel: niedrige Priorität)
- geplant mit Liste aus mehreren möglichen Wörtern
- "random" Bibliothek in Python-Code der custom action nutzen, mit Indizes: listenName[random.randint]
- => so random Wort einfügen in dispatched message
## Issue # 43 A 
- (Dialogverbesserung)
- mit if-Schleifen und gespeicherten entity-slots: bei versch. slots jeweils personalisierte Antwort
## Issue # 44 Y

## Issue # 45 Y

## Issue # 46 S

## Issue # 47 S

## Issue # 49 Y

## Issue # 51 Y

## Issue # 52 S
