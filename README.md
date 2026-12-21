# Daily English

Fünfzehn Minuten am Tag, nur das, was in der Klausur drankommt.
Gebaut für **Business English M3W** (HTW Berlin, Modul 7512, Niveau B2.2).

**Benutzen:** Die Android-App unter [Releases](../../releases) installieren —
oder `index.html` herunterladen und im Browser öffnen. Die Datei läuft
eigenständig, ohne Server.

## Was drin ist

| Aufgabenart | Umfang |
|---|---|
| Lückentexte Wortbildung (Grundwort in die passende Form) | 7 Texte, 49 Lücken |
| Lückentexte Grammatik Aktiv (Verb in Klammern, richtige Zeitform) | 7 Texte, 49 Lücken |
| Lückentexte Grammatik Passiv (Verb in Klammern, Passiv in der richtigen Zeit) | 5 Texte, 35 Lücken |
| Lückentexte deutscher Wortkasten (mehr Wörter als Lücken) | 6 Texte, 36 Lücken |
| Lückentexte Präpositionen bei Trends (at, in, to, of, by, from, between) | 6 Texte, 48 Lücken |
| If-Clauses (Typ I, II, III: Lückentext, Umformen, Übersetzen — wie im Task sheet) | 7 Blöcke, 44 Aufgaben |
| Begriffe definieren / Begriff zur Definition finden | 60 Begriffe |
| Fokussätze aus dem Writing-Drill | 24, nur einzeln startbar |
| Synonyme für den Oral-Teil (zwei Synonyme in derselben Wortart) | 35 Wörter |

Essay, Reading und der mündliche Teil sind bewusst nicht in der App — die laufen im Chat mit Claude.

## Wie es funktioniert

**Start — 15 Minuten:** zwei Lückentexte (die Aufgabenarten wechseln sich ab,
dran ist, was am längsten nicht dran war), danach zwei Begriffe definieren und
zwei Begriffe finden und zu zwei Wörtern je zwei Synonyme nennen.

**Begründen bei jeder Lücke.** Bevor du ein Wort schreibst, legst du fest, was hingehört:

- **Wortbildung:** Wortart → Signalwort im Satz antippen → Feinfrage (Sache oder
  Person? Grundwort oder Gegenteil? welche Verbform?) → schreiben
- **Grammatik:** Zeitsignal antippen → Zeitform → schreiben. Aktiv und Passiv sind zwei
  getrennte Aufgabenarten, nie gemischt — wie in der Klausur, wo es vorher angesagt wird.
- **Wortkasten:** Wortart → deutsches Wort aus dem Kasten → englisch schreiben
- **If-Clauses:** Typ bestimmen (I möglich, II unwahrscheinlich, III vorbei) → Form für
  if-Satz und Hauptsatz wählen → schreiben. Beim Übersetzen kann man eine andere,
  richtige Wortwahl selbst als richtig werten; der Export markiert das für Claude.
- **Präpositionen:** Wie würdest du die Stelle auf Deutsch sagen — um, auf, von … auf, bei,
  von (nach Nomen), im, zwischen? → englische Präposition antippen (um = by, auf = to,
  bei = at, im = in …)

Liegst du bei einem Schritt falsch, zeigt die App sofort die Regel und markiert
das Signalwort im Text. Nach dem Schreiben kommt immer die ganze Begründung.
Die Begründungen werden aus festen Regelbausteinen zusammengesetzt, damit jede
gleich aufgebaut ist.

**Runde für Claude kopieren:** Nach jeder Runde kopiert der Knopf die ganze Runde —
jede Lücke mit Satz, Antwort, Lösung, Begründungsschritten und Zeit in Sekunden,
die Definitionen, Begriffe und Synonyme, dazu das Fehlerbild über alle Runden. In Claude einfügen: Claude wertet
aus und trägt die Runde als Durchlauf ein.

**Fehlerbild:** zeigt pro Aufgabenart, bei welchem Schritt du am häufigsten
danebenliegst, und was du stattdessen gewählt hast. Lässt sich kopieren.

**Klausurmodus:** ohne Begründungsschritte, nur schreiben — für die letzten Wochen vor der Klausur.

Die Eingabefelder schalten Rechtschreibhilfe und Autokorrektur ab, soweit der
Browser das zulässt — die Klausur wird auf Papier geschrieben.

## Neue Lückentexte

Stehen in `GAPTEXTS` in `index.html`. Jede Lücke trägt ihre Tags (Wortart,
Signalwörter, Art des Signals, Zeitform …); die Begründung entsteht daraus.
Signalwörter müssen im selben Satz stehen wie die Lücke.

## Wo der Fortschritt liegt

Im `localStorage` des Browsers, Schlüssel `dailyEnglish.v2`. Nichts wird
hochgeladen, nichts verlässt das Gerät. Alte Stände bleiben lesbar.

**Das heißt auch: Browserdaten löschen löscht den Fortschritt.**
Unter *Übungen → Fortschritt sichern oder zurückholen* gibt es deshalb eine
Sicherung als Datei oder als Text.

## Technisch

Eine einzige HTML-Datei. Kein Build, keine Abhängigkeiten, keine Netzwerkzugriffe.
Läuft nach dem ersten Laden offline. Hell und dunkel, für Handy gebaut.

Die Android-App ist dieselbe Datei in einer WebView-Hülle (Capacitor).
Sie ist selbst signiert — Android warnt deshalb bei der Installation.

Gebaut wird sie automatisch: Jede Änderung an `index.html` auf `main` startet den Workflow
*Android-App bauen* (`.github/workflows/android.yml`). Er erzeugt das Capacitor-Projekt neu,
signiert mit dem eigenen Schlüssel (Secrets `ANDROID_KEYSTORE_B64`, `ANDROID_KEYSTORE_PASSWORD`)
und legt die APK als Release an. Von Hand: Actions → Android-App bauen → Run workflow.
