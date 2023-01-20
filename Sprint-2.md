# erste Ideen Sprint 2 Implementierungen 
- für slots color, personality_type und art_style : jeweils personalisierte Prompts schreiben 
- Prompts implementieren mit mehreren Listen für mögliche slots -> 
- Buttons bei store_form_choice mit Bildern umsetzen 
- HTML / Website Hintergund gestalten 
- Verbessern Dialoge Verständlichkeit/ mehr Fehlervermeidung 
- Verhalten bei Fehlern User: NLU Fallback implementieren (siehe rasa docs)

# Usability Testing
<p align="left">
  <img width="100%" src="https://user-images.githubusercontent.com/116882949/213802618-4ee162ec-18cb-47e1-ac5b-cc40b42301ee.png">
</p>

<p align="left">
  <img width="100%" src="https://user-images.githubusercontent.com/116882949/213803356-53a08828-230d-49b1-b38c-89de1115b738.png">
</p>




# Dokumentation der Issues 

## Issue # 16 S
- favicon in chatbot ordner reingetan, funktioniert auch bei jedem
- HTML wurde ab und an angepasst, letztendlich sich für ein ganz schlichtes Design entschieden, da Fokus auf der Implementierung des Bots liegt

## Issue # 37 S
- HTML wurde ab und an angepasst, letztendlich sich für ein ganz schlichtes Design entschieden, da Fokus auf der Implementierung des Bots liegt
- Farblich angepasst an Bot (pink, petrol)
- Beschreibung des Bots direkt am Anfang

## Issue # 39 A
- in Rasa Forum nachgelesen, keine Implementationsmöglichekeit mit kombinierten Buttons und Bildern gefunden die bei Rasa Web funktionieren
- Alternative gefunden: Emojis statt Bildern = in Buttons bei responses eingsetzt
- bisherige Struktur sonst einfach beibehalten (keine custom action gemacht)
## Issue # 40 A
- in Rasa Forum nachgelesen, keine Implementationsmöglichekeit mit kombinierten Buttons und Bildern gefunden die bei Rasa Web funktionieren
- Einigung auf keine Bilderm, dafür unpopuläre Stile entfernt, sodass Bilder überflüssig geworden sind 
## Issue # 41 Y
- Bilder gesammelt, die man einfügen könnte
- Ein Bild implementiert, wenn Paige nach dem Persönlichkeitstyp fragt
## Issue # 42 A
- (eigentlich geplant, aber Zeitmangel: niedrige Priorität)
- geplant mit Liste aus mehreren möglichen Wörtern
- "random" Bibliothek in Python-Code der custom action nutzen, mit Indizes: listenName[random.randint]
- => so random Wort einfügen in dispatched message
## Issue # 43 A 
- (Dialogverbesserung)
- mit if-Schleifen und gespeicherten entity-slots: bei versch. slots jeweils personalisierte Antwort
## Issue # 44 Y
- style.css mit stylesheet mergen
## Issue # 45 Y
- Emojis im Chat eingefügt, um die Stimmung von Paige darzustellen
- Emojis auch für Buttons z.B. bei der Formenauswahl eingefügt
## Issue # 46 S
- Die Dialoge wurden noch mehr an die Persönlichkeit von Paige angepasst
- Man merkt ganz klar ihre verrückte, kreative und freundlich/lustige Art
- Emojis untermalen das ganze nochmal stärker
- IMGs und GIFs wurden auch zu einigen Dialogen hinzugefügt, da auch das nochmal den Chat mit ihr persönlicher gestaltet

## Issue # 47 S
- Das Logo wurde kaum mehr verändert außer Kleinigkeiten wie Farbtöne oder Platzierungen von gewissen Objekten
- Das Logo zeigt klar, um wen es sich da handelt, nämlich um einen Bot und um Kreativität

## Issue # 49 Y
- Zuerst einzelne Konzepte für das digitale Zuhause zusammengetragen, daraufhin für eines entschieden
- Das Bild vom digitalem Zuhause wird in einem Poster dargestellt, in dem auch z.B. die Geschichte des bots steht
## Issue # 51 Y
- Script für die Testings auf miro erstellt, Punkte aufgeschrieben zu was man die Test Personen anregen soll, zB Paige zu fragen, wer sie ist/ wie sie heißt
## Issue # 52 S
- Ergebnisse des Usability testings auf Miro zusammengetragen, und die Punkte die verbessert werden müssen nach Priorität sortiert
