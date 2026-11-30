---
redirect_from: /FAQ.html
---
# Häufige Fragen

Steht deine Frage nicht dabei oder klemmt etwas, dann schreib ein
[Issue](https://github.com/tgd1975/pytree-adventskalender/issues/new/choose).

## Einrichten

### Windows warnt vor der Installationsdatei

Beim Herunterladen meldet der Browser womöglich, die Datei werde nicht häufig heruntergeladen. Dann bei der Datei auf
**…** und **Beibehalten** klicken (fragt Edge noch einmal: **Mehr anzeigen**, **Trotzdem beibehalten**). Beim
Doppelklick meldet Windows „Der Computer wurde durch Windows geschützt“: **Weitere Informationen**, dann **Trotzdem
ausführen**. Was die Datei tut, steht in ihren ersten Zeilen.

### VS Code ist schon auf meinem Rechner

Die Installationsdatei legt ein eigenes VS Code in einen eigenen Ordner, deines bleibt, wie es ist. Du kannst die
Erweiterung auch in dein VS Code holen: `pytree-adventskalender-….vsix` unter
[Releases](https://github.com/tgd1975/pytree-adventskalender/releases/latest) laden, dann in VS Code links auf das
Symbol mit den vier Kästchen, oben **…** und **Aus VSIX installieren** (englisch **Install from VSIX**). Python holst
du dann wie im nächsten Abschnitt.

### VS Code meldet „Python fehlt noch“

Hast du die Installationsdatei benutzt, starte VS Code über das Symbol **Der schlafende Baum**. Ein anderes VS Code
auf dem Rechner kennt das mitgebrachte Python nicht.

Ohne Installationsdatei führt der Knopf **Werkstatt einrichten** in der Meldung zum Schritt **Python**. Dort startet
**Python installieren** den passenden Befehl im Terminal. Unter Windows danach VS Code ganz schließen, wieder öffnen
und **Python suchen** drücken.

### VS Code will, dass ich mich anmelde

Das ist Copilot, die KI in VS Code. Für den Adventskalender brauchst du kein Konto. Im großen Fenster beim ersten
Start unten rechts **Continue without Signing In** wählen; später **Sign In** (**Anmelden**) einfach übergehen und den
Chat rechts mit dem **×** schließen. Eine KI, die mitschreibt, nimmt dir genau das Knobeln ab, bei dem du Python
lernst. Deshalb schaltet der Schritt **Einstellungen** sie in der Werkstatt aus; mit der Installationsdatei ist sie
von Anfang an aus.

### VS Code zeigt „Get started“ oder „Make it yours“

Das ist die Einführung von VS Code selbst: Farben, Schrift und was es sonst kann. Für den Adventskalender brauchst du
sie nicht, schließ sie einfach. Durch alles, was der Kalender braucht, führt die Erweiterung selbst mit **Werkstatt
einrichten**.

### VS Code zeigt „Restricted Mode“

Dann vertraut VS Code der Werkstatt noch nicht, und die Erweiterung kann deine Programme nicht starten. Unten links
auf **Restricted Mode** klicken (deutsch **Eingeschränkter Modus**), dann **Trust** (**Vertrauen**). Die Dateien in
der Werkstatt hat die Erweiterung selbst angelegt.

### Linux: VS Code als Flatpak

Ein VS Code aus Flathub sieht das Python des Systems nur über Umwege. Nimm VS Code als `.deb` von
[code.visualstudio.com](https://code.visualstudio.com/), als Snap oder über die Installationsdatei.

### Geht das auch auf dem Mac?

Ja, ab macOS 13 (Ventura), mit Intel- oder M-Chip. Lade `installieren-macos.sh` von der
[Seite des Hefts](index.md#die-werkstatt-einrichten) herunter, öffne das **Terminal** (**cmd+Leertaste**, `Terminal`
eintippen, **Enter**) und tippe `bash ~/Downloads/installieren-macos.sh`. Fragt das Terminal, ob es auf den Ordner
**Downloads** zugreifen darf: **OK**. Danach liegt **Der schlafende Baum** im Dock. Deine Werkstatt liegt auf dem Mac in
deinem Benutzerordner, nicht in „Dokumente“.

### Auf dem Mac fragt ein Fenster, ob ich „Befehlszeilen-Entwicklerwerkzeuge“ installieren will

Klick auf **Abbrechen**. Das Fenster kommt, wenn etwas Apples eigenes `python3` aufruft, das ohne diese Werkzeuge nur
ein Platzhalter ist. Der Kalender braucht es nicht: Das Installationsskript bringt sein eigenes Python mit, und ohne
Skript installiert **Python installieren** in der Erweiterung Python von python.org.

### Im Heft steht Strg – welche Taste ist das auf dem Mac?

Meist **cmd**: kopieren **cmd+C**, einfügen **cmd+V**, Zeilen auskommentieren **Umschalt+cmd+7**. Nur ein laufendes
Programm im Terminal hältst du mit **ctrl+C** an (die Taste heißt auf dem Mac „control“). Und wo im Heft `python`
steht, tippst du auf dem Mac `python3`.

### Mein Mac hat macOS 13 oder 14 – bekomme ich noch Updates?

Der Kalender läuft. VS Code hört auf diesen Systemen mit der Fassung 1.149 (Dezember 2026) auf, neuere gibt es von
Microsoft dafür nicht. Das Installationsskript weiß das und bleibt bei der letzten Fassung, die läuft; die Erweiterung
für den Kalender bekommt weiter Korrekturen.

### Ohne Baum mitmachen

Dafür gibt es die Erweiterung in einer Fassung mit dem [Baum am Bildschirm](index.md#der-baum-am-bildschirm). Er steht
in VS Code neben deinem Programm und wird bedient wie der echte: ein Knopf zum Ein- und Ausschalten, acht Schalter,
zwei Knöpfe. Das nächste Türchen geht dort erst auf, wenn der Baum den Code des Tages angenommen hat. Zwischen den
beiden Fassungen kannst du jederzeit wechseln; deine Lösungen und dein Fortschritt in VS Code bleiben. Jeder Baum
merkt sich aber seinen eigenen Stand, auch der am Bildschirm. Was einer noch nicht kennt, gibst du ihm der Reihe nach
ein; die Codes stehen in VS Code bei jedem gelösten Türchen.

### Der Baum am Bildschirm bleibt stumm

Unter Ubuntu spielt VS Code keinen Ton, wenn es als Snap installiert ist – so installiert es das App Center. Das liegt
an VS Code, nicht am Baum. Unter dem Baum steht dann **Im Browser öffnen**: Dort steht derselbe Baum, mit Ton. Für
immer hilft VS Code als `.deb` von [code.visualstudio.com](https://code.visualstudio.com/); deine Werkstatt bleibt,
wie sie ist.

## Unterwegs

### Was ist wo in VS Code?

- **Ganz links** steht eine schmale Leiste mit Symbolen. Das **Bäumchen** ist der Adventskalender, das Blatt-Symbol
  ganz oben der **Explorer** mit den Dateien deiner Werkstatt. Ein Klick öffnet den Bereich, ein zweiter klappt ihn zu.
- **Daneben** steht, was zum Symbol gehört, beim Bäumchen die 24 Türchen: ⭐ ist gelöst, 🔒 geht auf, sobald das
  vorige gelöst ist. Oben in dieser Spalte öffnet das Haus die **Startseite** mit allen Türchen, das Buch das Heft
  als PDF.
- **In der Mitte** steht die Aufgabe des Türchens mit **▶ Ausprobieren** und **✔ Prüfen**, weiter unten die Tipps,
  der Code des Tages und die Knöpfe zum vorigen und nächsten Türchen.
- **Rechts** ist deine Datei, etwa `loesung_02.py`. Hier schreibst du dein Programm. Ausprobieren und Prüfen speichern
  sie vorher selbst. Mit dem Baum am Bildschirm steht er ganz rechts daneben.
- **Unten** liegt das **Terminal**. Dort läuft dein Programm, wenn du Ausprobieren drückst, und dort stehen seine
  Ausgaben und die Meldungen von Python.
- **Ganz unten links** zeigt 🎄 mit einer Zahl, wie viele Türchen du gelöst hast. Ein Klick darauf öffnet das nächste.

Über jeder Spalte stehen Reiter, einer je offene Datei oder Seite; das **×** am Reiter schließt sie.

### Wo liegt meine Arbeit?

Im Ordner **Adventskalender-1** unter **Dokumente** (auf dem Mac direkt in deinem Benutzerordner), je Türchen ein
Ordner `tuer_01` bis `tuer_24` mit deiner `loesung_01.py` bis `loesung_24.py`. Die gehören dir: Kein Update
überschreibt sie.

### Es gibt eine neue Fassung

Führ die Installationsdatei noch einmal aus, oder lade die neue `.vsix` und installier sie wie oben. Deine Lösungen
und dein Fortschritt bleiben. Welche Fassung du hast, siehst du in VS Code unter **Erweiterungen → Der schlafende
Baum**. Was sich geändert hat, steht bei den
[Releases](https://github.com/tgd1975/pytree-adventskalender/releases).

### Ich will an einem anderen Rechner weitermachen

Nimm den ganzen Ordner **Adventskalender-1** mit und leg ihn dort unter **Dokumente** ab (auf dem Mac in deinem
Benutzerordner), solange VS Code geschlossen ist. Der Fortschritt steckt in einer Datei darin und kommt mit.

### Mein Programm hört nicht auf

Hört eine Schleife nie auf, etwa weil sich in ihr nichts an der Bedingung ändert, läuft dein Programm nach
**Ausprobieren** im Terminal immer weiter. Klick ins **Terminal** und drück **Strg+C** (Mac: **ctrl+C**), das hält es an. Prüfen hält ein
solches Programm selbst an und sagt dir, dass es an einer Schleife hängt.

### Der Knopf Prüfen tut nichts

Öffne **Terminal → Neues Terminal**. Ist die Werkstatt offen, steht es schon im Ordner **Adventskalender-1**.
Dort prüft zum Beispiel `python pruefer.py tuer_06` (Mac und Linux: `python3`) Türchen 6 wie der Knopf und zeigt auch den Code
des Tages.

### Prüfen lehnt meine Lösung ab, obwohl sie stimmt

Dann ist vielleicht das Prüfgerät zu streng. Schreib ein Issue mit der Nummer des Türchens und deinem Code, dann wird
es nachgebessert. Dasselbe gilt, wenn es etwas durchlässt, das nicht stimmen kann.

## Issues

Für ein Issue brauchst du ein kostenloses Konto bei GitHub. Issues sind für alle lesbar. Bildschirmfotos kannst du
direkt ins Textfeld ziehen.
