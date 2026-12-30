# Lead-to-Onboarding

**Kurz:** Anfragen werden ohne Handarbeit zum Kontakt im CRM und bekommen in unter einer Minute eine Willkommensmail.

## Ergebnis
| | Vorher | Nachher |
|---|---|---|
| Zeit bis zur ersten Antwort | 2 bis 4 Tage (simuliert) | folgt nach dem Test in Modul 3 |
| Handarbeit pro Lead | rund 4 Minuten (gemessen, eine Messung) | folgt nach dem Test in Modul 3 |

Die Antwortzeit vorher stammt aus einem simulierten Discovery-Gespräch. Die Handarbeit ist gemessen, aber nur in einem Durchlauf. Details stehen in [scope.md](scope.md).

## Problem
Ein kleines Laufcoaching bekommt Anfragen über Instagram, Mail, Strava und Zettel nach dem Gruppenlauf, beantwortet sie abends nebenbei und lässt Interessenten so tagelang warten oder verliert sie ganz. Ziel ist, dass jede Formular-Anfrage in unter einer Minute eine persönliche Antwort bekommt und ohne Handarbeit im CRM landet.

## Lösung
Tally, n8n, Brevo, Gmail. Screenshot `workflow.png`: folgt in Modul 3.

## Wie es funktioniert
1. Formular schickt die Anfrage per Webhook an n8n
2. n8n prüft E-Mail und Einwilligung
3. Kontakt in Brevo anlegen oder aktualisieren
4. Willkommensmail senden

## Bewusst weggelassen
- Instagram- und Strava-DMs werden nicht automatisch erfasst. Dafür gibt es einen Textbaustein mit dem Formular-Link.
- Kein Newsletter. Er bräuchte eine eigene Zustimmung.
- Keine Mailstrecke über mehrere Tage, keine KI-Einordnung, keine Zahlungen.

## Wieso die Tools?

1. Brevo statt HubSpot, weil die Erstellung eines Demo-Kontos einfacher ist.
2. Tally als Formularsoftware, da es gute Verbindungen zu n8n hat.

## Nächste Schritte
1. Buchungslink in der Willkommensmail, damit das Hin und Her um den Termin ganz wegfällt.
2. Weitere Schritte folgen nach dem MVP.

## Selbst ausprobieren
`workflow.json` (folgt in Modul 3) in n8n importieren, eigene Credentials für Brevo und Gmail anlegen.

Alle Daten sind fiktiv (Demo-Marke).
