# Lead-to-Onboarding

**Kurz:** Anfragen werden ohne Handarbeit zum Kontakt im CRM und bekommen in unter einer Minute eine Willkommensmail.

## Ergebnis
| | Vorher | Nachher |
|---|---|---|
| Zeit bis zur ersten Antwort | ... | ... |
| Handarbeit pro Lead | ... | ... |

## Problem
...

## Lösung
Tally, n8n, Brevo, Gmail. Screenshot: `workflow.png`

## Wie es funktioniert
1. Formular schickt die Anfrage per Webhook an n8n
2. n8n prüft E-Mail und Einwilligung
3. Kontakt in Brevo anlegen oder aktualisieren
4. Willkommensmail senden

## Bewusst weggelassen
...

## Wieso die Tools?

1. Brevo statt HubSpot, weil die Erstellung eines Demo-Kontos einfacher ist.
2. Tally als Formularsoftware, da es gute Verbindungen zu n8n hat.

## Nächste Schritte
...

## Selbst ausprobieren
`workflow.json` in n8n importieren, eigene Credentials für Brevo und Gmail anlegen.

Alle Daten sind fiktiv (Demo-Marke).
