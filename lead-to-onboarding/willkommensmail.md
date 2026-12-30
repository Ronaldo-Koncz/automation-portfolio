# Willkommensmail

Demo-Marke, fiktiv: Seeblick Laufcoaching und die Unterschrift „Kathrin“ sind erfunden. Alle Daten sind Testdaten.

Diese Mail schickt der Workflow automatisch, sobald eine Anfrage über das Formular eingeht. Sie ist kurz, du-Form, ohne Preise und ohne Buchungslink. Der nächste Schritt ist ein kostenloses Erstgespräch von etwa 30 Minuten, die Terminvorschläge kommen per Antwort auf die Mail. Die Inhaberin hat die Vorlage am 2026-12-30 freigegeben (im Rollenspiel, gespielt von Claude).

## Betreff

```
Schön, dass du dich meldest, {{vorname}}
```

## Text

```
Hey {{vorname}},

schön, dass du dich meldest! {{interesse_satz}}

Ich helfe dir gern dabei, {{ziel_satzteil}}. Du musst nicht schnell sein, nur anfangen.

Wenn du magst, sprechen wir in einem kostenlosen Erstgespräch (etwa 30 Minuten) darüber, was du vorhast und wie ich dich unterstützen kann. Schick mir dafür einfach drei Termine, die dir passen, als Antwort auf diese Mail. Ich suche mir einen davon aus und sage dir Bescheid.

Liebe Grüße
Kathrin
Seeblick Laufcoaching
```

## Platzhalter

| Platzhalter | Wird ersetzt durch |
|---|---|
| `{{vorname}}` | Vorname aus dem Formular |
| `{{interesse_satz}}` | ein Satz je Interesse, siehe Tabelle unten |
| `{{ziel_satzteil}}` | ein Satzteil je Ziel, siehe Tabelle unten |

## Sätze je Interesse

Der Satz bestätigt, was angefragt wurde. Beim Gruppenlauf macht er klar, dass man ohne Termin mitlaufen kann. Das Erstgespräch bleibt als freundliches Angebot in allen Varianten stehen.

| Interesse im Formular | `{{interesse_satz}}` |
|---|---|
| Einzelcoaching | Du interessierst dich für ein Einzelcoaching mit persönlichem Laufplan. |
| Ernährung | Du interessierst dich für eine Ernährungsberatung rund ums Laufen. |
| Coaching + Ernährung | Du interessierst dich für Coaching und Ernährung zusammen. |
| Gruppenlauf / Run-Club | Du möchtest bei den Gruppenläufen oder im Run-Club dabei sein. Zum Mitlaufen brauchst du keinen Termin, komm einfach donnerstags am See vorbei. |

## Satzteile je Ziel

Die Werte aus dem Formular passen grammatisch nicht direkt in einen Satz. Darum übersetzt eine kleine Tabelle jeden Wert in einen Satzteil, der hinter „Ich helfe dir gern dabei, …“ steht. Ist das Feld leer oder unbekannt, gilt der Satzteil von „Sonstiges“.

| Ziel im Formular | `{{ziel_satzteil}}` |
|---|---|
| erster 10er | deinen ersten 10er zu laufen |
| erster Halbmarathon | deinen ersten Halbmarathon zu laufen |
| wieder anfangen | wieder ins Laufen zu kommen |
| Sonstiges | dein Laufziel zu erreichen |

## Beispiel

Testlead: Sarah Musterfrau, Interesse „Coaching + Ernährung“, Ziel „erster Halbmarathon“ (fiktiv).

```
Betreff: Schön, dass du dich meldest, Sarah

Hey Sarah,

schön, dass du dich meldest! Du interessierst dich für Coaching und Ernährung zusammen.

Ich helfe dir gern dabei, deinen ersten Halbmarathon zu laufen. Du musst nicht schnell sein, nur anfangen.

Wenn du magst, sprechen wir in einem kostenlosen Erstgespräch (etwa 30 Minuten) darüber, was du vorhast und wie ich dich unterstützen kann. Schick mir dafür einfach drei Termine, die dir passen, als Antwort auf diese Mail. Ich suche mir einen davon aus und sage dir Bescheid.

Liebe Grüße
Kathrin
Seeblick Laufcoaching
```
