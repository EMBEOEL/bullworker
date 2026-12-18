# Bullworker Trainer 💪

Trainingsapp für den Bullworker – eine einzige Datei (`index.html`), läuft offline in jedem Browser (Handy & Desktop), speichert alle Daten lokal im Browser (localStorage).

## Funktionen

- **Federfarben** mit anpassbaren kg-Werten (Gelb, Grün, Rot, Blau, Schwarz)
- **Kilo & Zeit** pro Satz erfassen
- **Trainings-Timer** für isometrisches Halten (+10 s Option) und **Pausentimer** mit Signalton
- **Letzte Werte übernehmen**: Federfarbe, kg, Zeit und Wiederholungen vom letzten Training werden automatisch vorbelegt
- **Fortschritt speichern**: Trainingsprotokoll, Statistiken und Kurvendiagramm pro Übung
- **Eigene Übungen** erstellen – mit **Bild**, Emoji-Icon und **Beschreibung**; Übungen sind durchsuchbar
- **Eigene Trainingspläne** zusammenstellen (inkl. Ganzkörper-Vorlage per Klick) – keine vorinstallierten Pläne
- **Startmenü** beim Öffnen: Woche (Mo–So) mit geplanten Plänen, letzte Trainings und Schnellstart aller eigenen Trainingspläne
- **Wochenplan (v1.6)**: pro Wochentag frei wählen zwischen Training (Plan), 😴 Ruhetag oder frei
- **Satzmarkierungen & Übersicht** während des Trainings: Satzzahl pro Übung, erledigte Sätze mit ✓
- **Trainingssteuerung (v1.4)**: Pause-Button zum Anhalten/Fortsetzen, „Übung überspringen“, „Beenden & Speichern“ jederzeit
- **Countdown-Flow (v1.4/v1.5)**: 10 s Übung mit Countdown → automatisch 30 s Pause mit Countdown; beide Countdowns mit Vorschau sichtbar; Pausen-Countdown jederzeit unterbrechen oder überspringen
- **Töne (v1.5/v1.9)**: unterschiedlicher Start- und End-Ton für Übung und Pause; in den letzten **5 Übungssekunden** bzw. **10 Pausensekunden** rote blinkende Anzeige + Warnton je Sekunde
- **Trainingsende (v1.9)**: Soll/Haben-Auswertung (geplante vs. erledigte Sätze), grafische Darstellung der trainierten Muskelgruppen, automatische lokale Sicherung des Trainings
- **Körpermessungen (v1.9/v1.10)**: Gewicht, Brust, Taille, Bizeps, Hüfte, Oberschenkel – mit Verlaufsdiagramm, Auswahl der Metrik und **editierbaren Einträgen** (✎)
- **Import/Export-Button (v1.9)**: fragt bei Klick, ob importiert oder exportiert wird; Export-Ziele: Teilen-Menü (Cloud/Mail/Chat), lokaler Download oder E-Mail
- **Update-Button (v1.9)**: sichtbar direkt in der Kopfzeile (🔄) und unter „Daten → App-Update“
- **Neu in v1.28**: **Speicherstatus-Anzeige korrigiert** – die Karte „💾 Speicher“ unter Daten fragt jetzt den Schutz-Status erst **nach** der Bestätigung der Schutzanfrage ab (und erneut nach 2,5 Sekunden), statt daneben anzuzeigen; außerdem wird die Schutzanfrage bei jedem Anzeigen der Karte erneuert, falls der Browser sie zurückgezogen hat
- **Neu in v1.27**: **Emoji-Feature komplett entfernt + Wiederherstellungs-Fehler behoben** – der Fehler, warum in v1.26 trotzdem noch Icons sichtbar waren: stellte die App die Daten aus dem IndexedDB-Notbackup wieder her, lief die Emoji-Entfernung nicht noch einmal; jetzt werden bei **jedem Start** und auch **nach jeder Notbackup-Wiederherstellung** automatisch alle Übungs-Emojis entfernt; Emoji-Feld und Icon-Auswahl im Übungs-Editor wurden vollständig entfernt (Übungen haben nur noch Name, optionales Foto, Beschreibung und Werte); auch die Deko-Emojis an den Plan-Vorschlag-Buttons und Wochentagen wurden entfernt
- **Neu in v1.26**: **Alle Übungs-Emojis entfernt** – auch die Symbole an den Übungen (💥 💪 🎯 …) sind jetzt komplett weg; Übungen werden nur noch mit Klartext-Namen und optional eigenem Bild angezeigt; wer möchte, kann im Übungs-Editor weiterhin frei ein eigenes Emoji (optional) oder ein Foto hinterlegen
- **Neu in v1.25 (Datensicherheit)**: **Speicherschutz gegen automatische Löschung** – die App fordert vom Browser permanenten Speicher an (`navigator.storage.persist()`), damit Android die Trainingsdaten nicht mehr unter Speicherdruck löschen kann; **IndexedDB-Notbackup** – jede Speicherung wird zusätzlich in einer zweiten, unabhängigen Browser-Datenbank gespiegelt, und falls der normale Speicher je leer sein sollte, stellt die App die Daten beim Start automatisch daraus wieder her; **robusteres Speichern** – bei vollen Speicher werden zuerst automatische Sicherungen reduziert, dann erst Bilder (Übungen und Verlauf bleiben immer erhalten); **Speicher-Karte unter „Daten“** – zeigt belegten Speicherplatz und ob die Daten vor automatischer Löschung geschützt sind
- **Neu in v1.24**: **Alle Muskelgruppen-Icons/Emojis entfernt** – die Kennzeichnung der Muskelgruppen erfolgt jetzt ausschließlich über die klaren Textnamen (in Auswahlmenüs, Übungsliste, Soll/Haben-Auswertung und Muskelgruppen-Diagramm); der „Gruppe“-Button in der Icon-Auswahl wurde entfernt, Übungsemojis können weiterhin frei gewählt werden
- **Neu in v1.23**: **Neue Muskelgruppen-Icons: klare Körper-Silhouetten** – statt schwer verständlicher Emojis zeigt die App jetzt gezeichnete Körper-Icons, bei denen die jeweilige Muskelgruppe rot hervorgehoben ist (Brust, Rücken, Schultern, Arme, Bauch, Beine, Po, Waden); die Icons erscheinen in der Übungsliste, in der Soll/Haben-Auswertung und im Muskelgruppen-Diagramm; im Übungs-Editor zeigt eine **Live-Icon-Vorschau** direkt neben der Muskelgruppen-Auswahl das passende Körper-Icon (die Auswahlmenüs selbst zeigen jetzt nur noch die klaren Gruppennamen ohne Emoji)
- **Neu in v1.22**: Standard-Muskelgruppen final: **Arme, Beine, Brust, Rücken, Schultern, Bauch, Po** („Obere Brustmuskel“ und „Waden“ wieder aus der Standardliste entfernt – bereits zugewiesene Übungen bleiben davon unberührt)
- **Neu in v1.21**: Die Standard-Muskelgruppenlisten enthält jetzt zusätzlich **„Obere Brustmuskel“**; auf die Aufteilung in Oberarme/Unterarme wurde verzichtet („Arme“ genügt)
- **Neu in v1.20**: **Klarere Muskelgruppen-Icons** – neue, deutlich erkennbare Symbole (u. a. 💪 Oberarme, ✊ Unterarme, 🦾 Arme, 🏋️ Schultern, 🔺 Obere Brustmuskel); beim Anlegen **eigener Muskelgruppen** kann man jetzt ein **Icon auswählen** (nummerierte Liste); eigene Gruppen-Icons erscheinen überall (Editor, Filter, Soll/Haben-Auswertung)
- **Neu in v1.19**: **Eigene Muskelgruppen** – im Übungs-Editor kann man über „＋ Eigene Gruppe …“ eine beliebige eigene Muskelgruppe anlegen (erscheint danach in allen Auswahl- und Filtermenüs); **Zweite Muskelgruppe** – jede Übung kann optional eine zweite Muskelgruppe bekommen (z. B. Brust + Schultern); beide Gruppen erscheinen in Übungsliste, Plan-Editor, Soll/Haben-Auswertung, und das Muskelgruppen-Diagramm zählt beide Gruppen; Gruppenfilter und Suche berücksichtigen beide Gruppen
- **Neu in v1.18 (Fehlerbehebung)**: **Gelöschte Übungen bleiben gelöscht** – die App merkt sich entfernte Übungen dauerhaft und setzt sie bei Updates/Neustarts nicht wieder ein; **selbst angelegte Übungen bleiben erhalten** (Speichern ist jetzt gegen vollen Browser-Speicher abgesichert: bei Speicherplatzmangel werden zuerst ältere automatische Sicherungen reduziert, mit Hinweis-Meldung); Übergibt man eine Übung mit gleichem Namen neu, wird sie natürlich wieder normal behandelt
- **Neu in v1.17**: **Display während des Trainings wach halten** – der Bildschirm bleibt bis zum Trainingsende eingeschaltet (Wake Lock); bei „⏸ Anhalten“ wird die Sperre nach **10 Sekunden** gelöst, damit das Display ausgehen kann, und beim „▶ Weiter“ sofort wieder aktiviert; beim Beenden/Abbrechen wird die Sperre gelöst (Android/Chrome; auf Geräten ohne Wake-Lock-Unterstützung bleibt alles beim Gewohnten)
- **Neu in v1.16**: **Kraft-Feld (Bullworker-Skala)** – neues Feld „Kraft (Skala, kg)“ bei den Übungen (Standardwert), im Plan-Editor, im Training pro Satz und im „Letztes Mal“-Hinweis; Kraft wird pro Satz gespeichert und erscheint in Trainingsprotokoll, Trainingsverlauf, Bestleistungen (Max Kraft) sowie in CSV/TXT-Exporten; **Muskelgruppen-Icons auswählbar** – Muskelgruppe jetzt als Auswahlmenü mit Icons, dazu eine Icon-Auswahl (12 Symbole + Gruppen-Icon) im Übungs-Editor; Icons erscheinen auch in der Soll/Haben-Auswertung und im Muskelgruppen-Chart
- **Neu in v1.15**: **Bullworker-Übungskatalog erweitert** auf 22 Übungen (neu: Schrägbank-Kompression, Ruderzug, Seitheben, umgekehrter Bizeps-Curl, Handgelenkszug, Bauchkompression stehend/seitlich, Beinstrecken, Beinbeuger, Innenschenkel-Kompression) – bestehende Installationen bekommen die neuen Übungen automatisch; **Auswahlmenüs mit Muskelgruppen-Filter** im Übungen-Tab und im Plan-Editor; **6 Trainingsplan-Vorschläge** (Ganzkörper – alle Muskelgruppen, Oberkörper, Arme, Bauch, Beine, Unterkörper) – jeder Vorschlag öffnet direkt den voll editierbaren Plan-Editor (Übungen entnehmen, Sätze/Feder/Zeit ändern, Reihenfolge verschieben)
- **Neu in v1.14**: Copyright einheitlich im Stil der Einkaufsliste – „Copyright © by eMBeOeL <Jahr> – unterstützt von Vibe. Alle Rechte vorbehalten.“ sichtbar unten in der App, im Quellcode-Kommentar (inkl. Hinweis „Nicht autorisiertes Kopieren, Verändern oder Weiterverbreiten ist untersagt.“) und als Meta-Angabe; Kopierschutz unverändert aktiv
- **Neu in v1.13**: Copyright-Hinweis ergänzt um **„Alle Rechte vorbehalten“** – „Copyright © <Jahr> by eMBeOeL · Alle Rechte vorbehalten“ unten in der App, im Quellcode und in den Kopierschutz-Hinweisen
- **Neu in v1.12**: **Copyright-Schutz** – „Copyright © by eMBeOeL“ mit Jahreszahl unten in der App, Kopieren/Ausschneiden/Kontextmenü der App-Inhalte blockiert (Eingabefelder bleiben frei); **BMI-Validierung** – Gewicht und Körpergröße dürfen nicht leer sein (Profil-Eingaben werden geprüft, statt eines falschen Werts erscheint ein Hinweis); **✓-Häkchen** hinter jeder Übung pro erledigtem Satz, komplett absolvierte Übungen bekommen einen grünen „erledigt“-Stempel
- **Neu in v1.11**: **BMI** bei den Körpermessungen (aus letzter Messung oder Profil-Gewicht, inkl. Einordnung und BMI je Messung in der Tabelle); während des Trainings Anzeige von **Trainingszeit** (ohne Pausen) und **Gesamtzeit** (live); **Kalorienverbrauch je Übung** und im Kopf; beim Beenden die **gesamten verbrauchten Kalorien** der Einheit
- **Kalorien-Schätzung (v1.4)**: über Profil (Geschlecht, Alter, Körpergröße, Gewicht) – Formel nach Mifflin-St-Jeor
- **Bestleistungen (v1.4)**: pro Übung höchstes Gewicht und höchste Wiederholungszahl, Diagramm umschaltbar zwischen kg und Wiederholungen
- **Trainings zusammenführen (v1.4)**: mehrere Trainings am selben Tag automatisch oder per Button zusammenführen
- **Trainingsverlauf (v1.4)**: alle gespeicherten Trainings mit kcal-Angabe, einzelne Trainings löschbar
- **Sätze im Plan-Editor (v1.4)**: „+ Satz“ / „– Satz“ pro Übung
- **Backup (v1.7/v1.8)**: Export über das **Teilen-Menü** (📤) oder als JSON-Download; zusätzlich **Verlauf als CSV (Excel)** und **TXT (Drucken)**; Import mit Sicherheitsabfrage (nur JSON)
- **Update-Button (v1.7)**: unter „Daten → App-Update“ lädt ein Button die neueste Version und startet die App neu

## Nutzung

Einfach `index.html` herunterladen und im Browser öffnen – oder über GitHub Pages hosten.

## 📱 Als Android-App installieren (PWA)

Die App ist eine installierbare Progressive Web App:

1. GitHub Pages aktivieren (Settings → Pages → Branch `main`)
2. `https://<nutzer>.github.io/bullworker/` in Chrome auf dem Android-Handy öffnen
3. Auf den Button **„📲 App installieren"** tippen (oder Chrome-Menü → *Zum Startbildschirm*)

Danach startet die App wie eine normale App aus dem Startbildschirm – **vollständig offline**, mit eigenem Icon und Fenster ohne Browser-Leiste. Alle Daten bleiben lokal auf dem Gerät.

*Zum Sichern der Daten (z. B. beim Gerätewechsel) vorher unter „Daten" exportieren.*
