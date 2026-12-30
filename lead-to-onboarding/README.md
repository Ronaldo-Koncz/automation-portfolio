# Lead-to-Onboarding

**Kurz:** Anfragen werden ohne Handarbeit zum Kontakt im CRM und bekommen in unter einer Minute eine Willkommensmail.

## Demo-Video
[![Vorschau: Formular absenden, die Willkommensmail erscheint im Postfach](demo-vorschau.gif)](demo.mp4?raw=true)

**[Ganzes Video herunterladen](demo.mp4?raw=true)** (48 Sekunden, ohne Ton). Fiktive Marke, Testdaten. Vom Absenden bis zur Mail im Posteingang vergingen in diesem Durchlauf 3,0 Sekunden.

## Ergebnis
| | Vorher | Nachher |
|---|---|---|
| Zeit bis zur ersten Antwort | 2 bis 4 Tage (simuliert) | rund 7 und 3,0 Sekunden (zwei Einzelmessungen) |
| Handarbeit pro Lead | rund 4 Minuten (gemessen, eine Messung) | keine |

Die Antwortzeit vorher stammt aus einem simulierten Discovery-Gespräch. Die Handarbeit ist gemessen, aber nur in einem Durchlauf. Nachher, erste Messung: Stoppuhr vom Absenden des Formulars bis zur Mail im Postfach (6,74 Sekunden), davon rund 3,9 Sekunden im n8n-Workflow. Zweite Messung: aus den Einzelbildern der Videoaufnahme, vom Klick auf „Anfrage senden“ bis die Mail im Posteingang erscheint (3,0 Sekunden). Details stehen in [scope.md](scope.md).

## Problem
Ein kleines Laufcoaching bekommt Anfragen über Instagram, Mail, Strava und Zettel nach dem Gruppenlauf, beantwortet sie abends nebenbei und lässt Interessenten so tagelang warten oder verliert sie ganz. Ziel ist, dass jede Formular-Anfrage in unter einer Minute eine persönliche Antwort bekommt und ohne Handarbeit im CRM landet.

## Lösung
Tally, n8n, Brevo, Gmail.

![Workflow in n8n: Webhook, Felder aufräumen, Prüfung, Brevo-Kontakt, Willkommensmail](workflow.png)

## Wie es funktioniert
1. Formular schickt die Anfrage per Webhook an n8n
2. n8n prüft E-Mail und Einwilligung
3. Kontakt in Brevo anlegen oder aktualisieren, mit Einwilligungsnachweis
4. Willkommensmail senden

## So sieht es aus
Echter Durchlauf am 30.12.2026: Testanfrage „Manfred Läufer“ (erfunden) über das Tally-Formular.

**Das Anfrageformular** ([selbst ansehen](https://tally.so/r/db6rdD)), Screenshot vom leeren Formular:

<img src="screenshots/formular.png" alt="Anfrageformular in Tally mit allen Feldern bis zur Einwilligung" width="420">

**Der Lauf in n8n**, alle Schritte erfolgreich:

![Erfolgreicher Lauf in n8n](screenshots/live-n8n-lauf.png)

**Der Kontakt in Brevo**, Felder automatisch ausgefüllt, Liste „Anfragen“:

![Kontakt in Brevo](screenshots/live-brevo-kontakt.png)

**Die automatische Willkommensmail:**

![Willkommensmail im Posteingang](screenshots/live-willkommensmail.png)

**Die gestoppte Zeit:**

![Stoppuhr mit 6,74 Sekunden](screenshots/live-stoppuhr.png)

## Sonderfälle getestet
Am 30.12.2026 mit Testdaten direkt an den Webhook geschickt, ohne Tally.

| Fall | Erwartet | Ergebnis |
|---|---|---|
| Dieselbe E-Mail kommt noch einmal | kein zweiter Kontakt | Kontakt wurde aktualisiert, keine Dublette. Die Willkommensmail wird dabei erneut verschickt. |
| Anfrage ohne Einwilligung | kein Kontakt, keine Mail | Der Lauf endet an der Prüfung. |

**Ohne Einwilligung** bleiben Brevo und Mail grau, sie werden nicht ausgeführt:

![Lauf ohne Einwilligung endet an der Prüfung](screenshots/test-ohne-einwilligung.png)

**Nach dem doppelten Eintrag** gibt es den Testkontakt Lisa weiterhin nur einmal:

![Kontaktliste in Brevo ohne Dublette](screenshots/test-keine-dublette.png)

## Einwilligungsnachweis
Der Workflow speichert die Einwilligung am Kontakt in Brevo, damit später sichtbar ist, wann jemand wozu zugestimmt hat:

| Feld | Inhalt |
|---|---|
| `EINWILLIGUNG` | Ja oder Nein |
| `EINWILLIGUNG_AM` | Zeitpunkt in UTC: die Absendezeit aus Tally, falls sie fehlt der Zeitpunkt des Laufs. Als Text, weil das Datumsfeld in Brevo keine Uhrzeit speichert. |
| `EINWILLIGUNG_TEXT` | der Satz, dem die Person zugestimmt hat |

<img src="screenshots/einwilligung-brevo.png" alt="Testkontakt Nina Nachweis in Brevo mit den drei Einwilligungsfeldern" width="240">

Geprüft zuerst mit Testdaten direkt am Webhook, am 30.12.2026 auch über das echte Tally-Formular bestätigt. Ältere Kontakte haben die Felder leer. Der Nachweis belegt nur, dass das Häkchen gesetzt war, nicht dass die E-Mail-Adresse der Person gehört.

## Grenzen
- n8n läuft lokal. Für den Test war es über einen temporären Cloudflare-Tunnel erreichbar, ein Dauerbetrieb ist das nicht.
- Wer das Formular zweimal abschickt, bekommt die Willkommensmail zweimal.
- Der Webhook prüft keine Signatur von Tally.

## Bewusst weggelassen
- Instagram- und Strava-DMs werden nicht automatisch erfasst. Dafür gibt es einen Textbaustein mit dem Formular-Link.
- Kein Newsletter. Er bräuchte eine eigene Zustimmung.
- Keine Mailstrecke über mehrere Tage, keine KI-Einordnung, keine Zahlungen.

## Wieso die Tools?

1. Brevo statt HubSpot, weil die Erstellung eines Demo-Kontos einfacher ist.
2. Tally als Formularsoftware, da es gute Verbindungen zu n8n hat.

## Nächste Schritte
1. Buchungslink in der Willkommensmail, damit das Hin und Her um den Termin ganz wegfällt.
2. Bei bekannter E-Mail keine zweite Willkommensmail senden.
3. Ausbaustufe: Double-Opt-in per Bestätigungslink, bevor Newsletter oder Werbung dazukommen.

## Selbst ausprobieren
[`workflow.json`](workflow.json) in n8n importieren, eigene Credentials für Brevo und Gmail anlegen und in Brevo die Kontaktattribute anlegen, die der Schritt „Brevo Kontakt“ sendet.

Alle Daten sind fiktiv (Demo-Marke).
