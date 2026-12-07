## Entwicklung einer KI-gestützen Content-Engine 
## Bachelorarbeit Sophia Freiwald (45546)


## Anwendung lokal starten

Im Ordner `streamlit`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
streamlit run app.py
```

Der OpenAI-Schlüssel steht in einer Datei `.env` neben `app.py` (wird nicht hochgeladen):

```
API_CHATGPT=sk-...
```

## Aufbau und Ordnerstruktur 
## In der Datei app.py ist die Logik und der Ablauf der App definiert
## In der Datei prompts.py ist die gesamte Promptarchitektur beschrieben 
## In der Datei hinweise.py sind die Regeln zur automatische Prüfung CI-Abweichungen, veraltete Angaben hinterlegt und Prüfung der Angaben passend zum Unternehmensprofil hinterlegt 
## In der Datei werbebild.py sind die Specs enthalten für die Erstellung der Bilder, Information zur Erstellung von Texten sowie dem KI-Hinweis enthalten
## In der Datei db.py liegt die Datenbankstruktur ab, in welcher die Unternehmensdaten bei der lokalen Nutzung der Anwendung einfließen.
## In der Datei style.css sind die Designanforderungen des Front-Ends abgelegt
## In der Datei content_engine.de ist die Datenerhaltung bei der lokalen Nutzung der Anwendung abgelegt. Hier fließen alle Unternehmensdaten ein 


## Die App ist Online auf Railway bereitstellen und kann unter folgendem Link erreicht werden:
## https://bachelorarbeit-freiwaldsophia-production.up.railway.app/

## Testaccount (Bei Nutzung über Railway)
## Email:funkenwerk-elektrotechnik@mail.de
## Passwort: 12345678

## Testaccount (Bei lokaler Benutzung)
## Email: krumeundbohne@mail.de
## Passwort: 12345678


## Wenn Sie die Funktionsweise das A/B-Test ausprobieren möchten, nutzen Sie bitte den folgenden Link:
## https://bachelorarbeit-freiwaldsophia-production.up.railway.app/?evaluation=1 

## Was fließt in den A/B-Test ein?
## Es werden zeitgleich zwei Beitragsvarianten mit den selben Angaben (Beitragsthema, Ziel, Specs. etc.) generiert
## Der Unterschied liegt in der Umsetzung. Eine Beitragsvariante wird mit der entwickelten Prompt-Architektur erstellt 
## und eine Beitragsvariante bekommt nur die Angaben zum gewünschten Beitragsziel übergeben. 
## Dies soll die Funktionsweise der entwickelten Prompt-Architektur aufzeigen.