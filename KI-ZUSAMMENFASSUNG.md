# Projektbeschreibung für eine KI: Ausredenschmiede (Büro) & Handwerkerschmiede

Du bekommst hier die vollständige Beschreibung von zwei fertigen, veröffentlichten Webseiten. Nutze sie, um Fragen dazu zu beantworten, Texte zu ergänzen oder die Seiten weiterzuentwickeln. Bitte halte dich an Aufbau, Ton und Technik wie beschrieben.

## 1. Worum geht es?

Zwei humorvolle „Notfallgeneratoren“: Per Knopfdruck entsteht eine fertig formulierte Ausrede für unangenehme (meist digitale) Momente, z. B. eine übersehene Mail oder ein vergessener Rückruf. Die Ausrede kann kopiert und direkt verwendet werden. Gedacht als augenzwinkerndes Geschenk/Werbemittel einer Selbstständigen an ihre Kundschaft, das ganze Jahr nutzbar (kein Neujahrsbezug).

- **Ausredenschmiede fürs Büro** – https://theopoula88.github.io/ausredenschmiede-buero/
- **Handwerkerschmiede** – https://theopoula88.github.io/handwerkerschmiede/

Beide sind getrennte Projekte (eigener Ordner, eigenes GitHub-Repository) und sollen nicht vermischt werden.

## 2. Bedienung (bei beiden gleich)

1. **Situation wählen** – 12 Knöpfe mit Emoji
2. **Regler „Tonlage“** (3 Stufen): Hochprofessionell · Technisch · Brutal ehrlich mit Charme
3. **Regler „Diplomatie-Algorithmus“** (3 Stufen): Kurz & knapp · Ausgewogen · Maximal diplomatisch
4. **„🔨 Ausrede schmieden“** – Funkenflug-Animation, Ergebnis erscheint
5. **„📋 Kopieren“** und **„🔁 Neu formulieren“**
6. **Glaubwürdigkeitsanzeige** (Spaß): Prozentbalken + Spruch, abhängig von der Tonlage

## 3. Wie eine Ausrede entsteht

Ausrede = **Einleitung + Kern + Schluss** (+ manchmal ein PS)

| Baustein | hängt ab von | Anzahl Varianten |
|---|---|---|
| Einleitung (`OPENERS[ton][diplomatie]`) | Tonlage + Diplomatie | je 4 |
| Kern (`SITUATIONS[situation][ton]`) | Situation + Tonlage | je 3 |
| Schluss (`CLOSERS[ton][diplomatie]`) | Tonlage + Diplomatie | je 4 |
| PS (`PS[ton]`) | Tonlage; nur ab „Ausgewogen“, Chance 35 % | je 3 |

- Varianten werden zufällig gewählt; derselbe Satz kommt nie zweimal hintereinander, die komplette Ausrede auch nicht.
- Bei „Kurz & knapp“ + „Hochprofessionell“ kann die Einleitung leer sein.
- Anrede immer **„Sie“**. Ton: höflich-witzig, nie beleidigend. Bei „brutal ehrlich“ selbstironisch und charmant.
- Kein Kern-Satz darf mit „Ehrlich gesagt“ o. Ä. beginnen, weil die ehrlichen Einleitungen das schon sagen.

## 4. Die Situationen

**Büro:** 🔋 Akku war leer · 📧 Mail übersehen · 📝 Aufgabe nicht erledigt · 📅 Meeting verpasst · 💬 Nachricht nicht beantwortet · 📎 Anhang vergessen · 🎥 Kamera oder Mikro im Call · ⏰ Zu spät zum Call · 📊 Präsentation nicht fertig · 🔐 Passwort vergessen · ↩️ Versehentlich „Allen antworten“ · 💾 Datei nicht gespeichert

**Handwerk:** 🚐 Termin beim Kunden verpasst · ⏰ Zu spät auf der Baustelle · 📦 Material fehlt · 🛠️ Auftrag noch nicht fertig · 📄 Angebot nicht geschickt · 🧾 Rechnung nicht geschrieben · 📞 Rückruf vergessen · 📧 Mail übersehen · 📸 Foto per Messenger nicht beantwortet · 🔧 Werkzeug vergessen · ⭐ Online-Bewertung nicht beantwortet · 🔋 Handy-Akku leer

Beispiel (Handwerk, brutal ehrlich, maximal diplomatisch):
> „Klartext vom Bau: Ich habe genau das eine Werkzeug nicht dabei, das ich heute brauche. Alle anderen 200 schon. Danke für Ihre Geduld. Beim nächsten Mal bringe ich Brötchen mit.“

## 5. Gestaltung

| | Büro | Handwerk |
|---|---|---|
| Stimmung | Schmiede, Glut | Werkstatt, Arbeitskleidung |
| Hintergrund | Dunkelbraun `#18130f` | Blaumann-Dunkelblau `#0e1621` |
| Hauptakzent | Glut-Orange `#ff7a1a` | Signalgelb `#ffc400` |
| Zweitakzent | Gold `#f5c04a` | Hellblau `#6fb8ff` |
| Ergebnis-Überschrift | „Frisch aus der Esse“ | „Frisch aus der Werkstatt“ |

Systemschrift (keine Web-Fonts), runde Karten, Funken-Animation, `prefers-reduced-motion` wird beachtet, auf dem Handy nutzbar.

## 6. Visitenkarte, Impressum

- Unten eine **Visitenkarte** „Ein Gruß von …“ mit Logo, Name, Firma, Tätigkeit, Webseite, E-Mail.
- Die Angaben stehen in **`meine-daten.js`** (Objekt `MEINE_DATEN`). Leere Felder zeigen blasse Platzhalter.
- **Bearbeiten-Modus nur lokal** (file:, localhost): Knopf „✏️ Visitenkarte bearbeiten“ mit Eingabefeldern; Logo per Klick wählbar (wird auf max. 400 px verkleinert und als Data-URL in `meine-daten.js` gespeichert). Speichern über die File System Access API (Edge/Chrome), sonst Download. Online ist der Knopf unsichtbar.
- **`impressum.html`** mit gelb markierten Platzhaltern (Angaben nach § 5 DDG, optionale Abschnitte gekennzeichnet; Handwerk zusätzlich mit Handwerkskammer/Handwerksrolle).

## 7. Technik

- Pro Projekt: `index.html` (HTML, CSS, JavaScript in einer Datei, ohne Frameworks), `impressum.html`, `meine-daten.js`, `README.md`
- Läuft komplett im Browser: **keine Datenbank, keine Anmeldung, keine API-Schlüssel, keine Speicherung von Besucherdaten**
- Veröffentlicht über **GitHub Pages**, Versionsverwaltung mit Git
- Code mit deutschen Kommentaren

## 8. Offene Punkte

- Visitenkarte und Impressum mit echten Angaben füllen (noch Platzhalter)
- Datenschutzerklärung ergänzen (GitHub Pages speichert technische Zugriffsdaten wie IP-Adressen)
- Erst danach den Link an Kundschaft verschicken
