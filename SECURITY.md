# Sicherheit

## Eine Lücke melden

Bitte **nicht als öffentliches Issue.** Nutzen Sie bei GitHub die private
Meldung: *Security → Report a vulnerability*. Die Funktion ist für dieses
Repository eingeschaltet; was Sie dort schreiben, sieht nur ich.

Dies ist meine persönliche Profilseite, kein Produkt mit Bereitschaftsdienst.
Eine Antwort kann ein paar Tage dauern. Ein Dankeschön gibt es trotzdem.

## Welche Stände gepflegt werden

Nur `main`. Die veröffentlichte Seite wird immer daraus gebaut; Releases gibt
es bewusst nicht.

## Angriffsfläche

Die Angriffsfläche ist mit Absicht fast leer:

- **Keine Formulare, keine Anmeldung, keine Datenbank.** Es gibt nichts
  einzugeben.
- **Kein clientseitiges JavaScript.** Die Seite ist statisch und kommt ohne
  aus.
- **Keine Cookies, keine Analyse, keine Anfrage an einen fremden Server.** Es
  wird nichts eingebettet, was von außen nachgeladen würde.
- **Keine Nutzerdaten.** Die einzige Verarbeitung sind Server-Protokolle beim
  Hoster, siehe Datenschutzerklärung.

Bleibt: die ausgelieferten Kopfzeilen, die Build-Kette und die Skripte unter
`scripts/`, die in der CI laufen.

## Was dafür getan ist

| Maßnahme | Wo |
|---|---|
| Sicherheits-Kopfzeilen und CSP | `vercel.json` |
| Erreichbarkeit und Kopfzeilen der Live-Seite werden geprüft | `.github/workflows/smoke.yml` |
| Verweise werden geprüft | `.github/workflows/links.yml` |
| Leistungs- und Qualitätsbudget | `.github/workflows/lighthouse.yml`, `lighthouse-budget.json` |
| Abhängigkeiten: Dependabot wöchentlich | `.github/dependabot.yml` |
| Dependabot-Sicherheitswarnungen und private Meldung | Repository-Einstellungen |
