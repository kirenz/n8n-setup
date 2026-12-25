# AGENTS.md: n8n einrichten

Kurs-Repo für „n8n einrichten“: ein Quarto-Buch mit vier Wegen zur eigenen n8n-Instanz und dazu der lauffähige Hetzner-Stack, den die Module `hetzner/` und `betrieb/` beschreiben. Das Repo ist öffentlich. Struktur, Befehle und Stand stehen in `README.md`, Architektur-Entscheidungen und gepinnte Versionen in `PROJECT.md`, die Kapitelreihenfolge in `_quarto.yml`.

Widerspricht ein anderes Dokument im Repo dieser Datei, gilt diese Datei.

## Veröffentlichung

- **Buch:** von Hand mit `quarto publish gh-pages`. Ein Push auf `main` ändert die Website nicht.
- **Stack:** Ein Push auf `main` wirkt sofort. Das Buch verlinkt `cloud-init.yaml` direkt auf `main`, und jeder neu angelegte Server klont das Repo von dort. Auch `anleitungen/streamlit-hetzner-agent.md` rufen fremde Coding-Agenten auf `main` ab.
- **Folien** gibt es hier nicht. Kommen welche dazu, entsteht zuerst das Kapitel, dann das Deck daraus.

## Buchstil

- **Stimme:** Vor dem Schreiben oder Überarbeiten von Kapiteltext den Skill `kurs-stimme` laden (Repo `kirenz/agents-skills`: Satzbau, KI-Marker, Redaktions-Pass). Wo er den Punkten hier widerspricht, gelten diese.
- **Wir-Form** im sichtbaren Text („Wir rufen die URL im Browser auf“), daneben beschreibende Sätze ohne Anrede („Drei Container reichen für den Start“). Kein du, kein Sie, kein „man“ und keine Bezeichnung der Lernenden („für Einsteiger“, „Teilnehmende“). Nur `anleitungen/streamlit-agent.qmd` ist bisher mit „Sie“ geschrieben.
- **Gedankenstriche:** weder lang (—) noch halblang (–), stattdessen Nebensätze, Kommas, Klammern oder Punkte. Zahlenbereiche ausschreiben („4 bis 7 €“).
- **Eine Lektion = ein Kapitel**, 5 bis 15 Minuten Lernzeit, ein H1. Slugs in kebab-case, beschreibend, ohne `modul-01`.
- **Callouts:** `.callout-tip` für Faustregeln und Analogien (längere mit `collapse="true"`), `.callout-note` für Hintergrund und Querverweise, `.callout-important` für Sicherheit und Fallstricke. Ein Titel ist bei `tip` und `important` Pflicht. Höchstens fünf je Kapitel. Mehr sind erlaubt, wenn jeder weitere einen Fachbegriff, ein Werkzeug oder eine Befehls-Mechanik erklärt.
- **Analogien** aus dem Berufsalltag (Werkstatt, Büro, Empfang und Archiv, Bibliothek, Labor, Kontrollraum), eine je Begriff. Keine Märchen, Zauberei, Cartoon-Tiere, Superhelden oder Kindergarten-Beispiele.
- **Kein Vorgriff** auf spätere Kapitel („in Modul X bauen wir …“), auch kein Abschnitt „Wie es weitergeht“. Querverweise beschreiben, was am Ziel steht.
- **Code:** Auf längere Blöcke folgt ein Callout, der sie erklärt.
- **Ton** ohne Werbesprache, Superlative und Selbstlob („anschaulich“, „sauber“). Es heißt „das LLM“. Emojis nur als Status in Tabellen.
- **Diagramme** als Textblock im Kapitel (Vorbild `hetzner/architektur.qmd`).

## Erklärtiefe

Vorausgesetzt wird nichts, auch kein Umgang mit Terminal, Servern oder Docker. Wichtiger als eine Definition zu jedem Begriff ist, dass der Gedanke verständlich wird.

- **Beim ersten Auftreten erklären:** jeden Fachbegriff, jedes Werkzeug und jede Befehls-Mechanik, am besten im Callout neben dem Schritt.
- **Ein Konzept pro Schritt.** Lieber drei einfache Sätze als einer mit fünf neuen Begriffen, lieber eine Liste mit je einem Gedanken als ein dichter Absatz.
- **Bild vor Begriff:** erst die Rolle beschreiben (Empfang, Archiv, Türsteher), dann das Fachwort nennen („So etwas nennt man Reverse Proxy“).
- **Details auslagern:** Ports, Header und Protokoll-Feinheiten entfallen oder stehen in einem eingeklappten Callout „Für Technisch-Interessierte“.
- **Grundbegriffe einmal ausführlich:** Terminal, Befehl, Platzhalter, Port, IP-Adresse und SSH erklärt `introduction.qmd`. Die Kapitel greifen sie kurz auf und bleiben für sich verständlich.
- **Befehle:** Platzhalter wie `<server-ip>` als „durch den eigenen Wert ersetzen“ kennzeichnen, mehrzeilige Befehle mit `\` als einen Befehl ausweisen, bei `nano` Speichern und Beenden erklären. Lautet ein Befehl unter Windows anders, bekommt er einen eigenen Reiter (`::: {.panel-tabset group="os"}`).

## Hands-on-Kapitel

Wird im Kapitel etwas selbst gebaut, gilt diese Reihenfolge der Abschnitte (Vorbild `hetzner/server-anlegen.qmd`):

1. Einleitung in ein bis zwei Sätzen
2. `## Zielbild`: Ergebnis und Liste der Stationen
3. `## Schritt für Schritt selbst bauen` mit `### Schritt 1`, `### Schritt 2` und so weiter
4. `## Fehler diagnostizieren`: Tabelle mit Symptom, Ursache und nächstem Schritt
5. `## Kontrollpunkt`: Lernziele, Verb im Infinitiv

Theorie steht im Callout neben dem passenden Schritt, nicht in einem Abschnitt davor.

## Stack

- **Kapitel mitziehen:** Eine Änderung am Stack ändert auch die Kapitel, die ihn beschreiben.
- **Versionen** mit konkretem Patch-Tag, nie `latest`. Eine neue Version in `.env.example`, `docker-compose.yml`, `PROJECT.md` und `README.md` zugleich eintragen.
- **Geheimnisse** nie einchecken. `cloud-init.yaml` erzeugt sie auf dem Server mit `openssl rand`.
- **Firewalls** lehnen alles ab außer 22, 80 und 443.
- **Kommentare im Code** ohne Anrede und ohne Wir-Form („Server löschen“). Sie erklären das Warum.

## Prüfen

`quarto render` läuft ohne Fehler, Warnungen inhaltlich ansehen.
