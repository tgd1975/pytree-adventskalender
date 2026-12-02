---
kopfbild: /assets/titel/schlafender-baum.svg
kopfbild_text: Ein kleiner Baum schläft auf einem verschneiten Hügel, darüber Mond und Sterne, daneben eine kleine Schlange.
---
<!-- ERZEUGT von aufgaben/werkzeug/baue_seite.py --heft 1_schlafend im Repo pytree – nicht von Hand ändern, dort ändern und neu bauen. -->
# 🎄 Der schlafende Baum

*Ein Adventskalender, der Python beibringt.*

Irgendwo steht ein kleiner Baum aus Leiterplatten und schläft. Er hat dreißig Lichter, einen Stern und eine Stimme –
aber wecken kann ihn nur, wer mit ihm in seiner Sprache spricht. Vierundzwanzig Türchen, jeden Tag eine kleine
Aufgabe in Python. Wer sie löst, bekommt einen Code, und der Baum erwacht ein Stück weiter. Bis er am 24. Dezember
ganz leuchtet.

**Vor dir steht ein schlafender Baum, und das Heft oder der Zettel dazu hat dich hierher geschickt? Dann bist du hier
genau richtig.**

## Die Werkstatt einrichten

Am einfachsten geht es mit einer Installationsdatei. Sie holt VS Code, Python und die Erweiterung, die dich durch die
24 Türchen begleitet, in einen eigenen
Ordner. Administratorrechte braucht es dafür nicht.

- **Windows:**
  [installieren-windows.cmd](https://github.com/tgd1975/pytree-adventskalender/releases/latest/download/installieren-windows.cmd)
  herunterladen und doppelklicken. Warnt Windows: **Weitere Informationen**, dann **Trotzdem ausführen**. Klappt der
  Doppelklick nicht, geht es in der Eingabeaufforderung: **Windows-Taste** drücken, `cmd` eintippen, **Enter**, dann
  `%USERPROFILE%\Downloads\installieren-windows.cmd` eintippen und **Enter** drücken.
- **Linux:**
  [installieren-ubuntu.sh](https://github.com/tgd1975/pytree-adventskalender/releases/latest/download/installieren-ubuntu.sh)
  herunterladen. Dann im Ordner **Downloads** die Datei mit der rechten Maustaste anklicken, **Eigenschaften** wählen
  und **Als Programm ausführbar** einschalten. Noch einmal rechts klicken und **Als Anwendung ausführen** wählen.
  Fehlen diese Einträge (älteres Ubuntu, anderer Dateimanager), geht es im Terminal: mit **Strg+Alt+T** öffnen,
  `bash ~/Downloads/installieren-ubuntu.sh` eintippen und **Enter** drücken.
- **Mac:**
  [installieren-macos.sh](https://github.com/tgd1975/pytree-adventskalender/releases/latest/download/installieren-macos.sh)
  herunterladen. Dann das **Terminal** öffnen (**cmd+Leertaste**, `Terminal` eintippen, **Enter**),
  `bash ~/Downloads/installieren-macos.sh` eintippen und **Enter** drücken. Fragt das Terminal, ob es auf den Ordner **Downloads**
  zugreifen darf: **OK**.

Danach startest du VS Code mit dem Symbol **Der schlafende Baum** auf dem Desktop, auf dem Mac im Dock. Wie es weitergeht,
zeigt dir die Erweiterung. Gibt es im Dezember eine neue Fassung, führst du die Installationsdatei einfach noch
einmal aus. Deine Lösungen und dein Fortschritt bleiben.

Von Hand geht es auch: Die Erweiterung `pytree-adventskalender-….vsix` liegt unter
[Releases](https://github.com/tgd1975/pytree-adventskalender/releases) beim neuesten Release „Der schlafende Baum“ bei den **Assets**, dazu braucht
es [VS Code](https://code.visualstudio.com/). Was die Installationsdateien genau tun, steht in ihren ersten Zeilen.

Läuft unter Windows, macOS (ab macOS 13, mit Intel- oder M-Chip) und Linux.

## Den Baum auf das erste Heft stellen

Ein Baum kann auf jedem Heft der Reihe stehen. Bevor du den ersten Code eingibst: Stecker ziehen, beide Knöpfe
halten und wieder einstecken, bis die Lichterketten abwechselnd blinken. Schalter auf `10000000`, **Bestätigen**.
Jedes Heft behält dabei seinen eigenen Stand. So sieht der Baum aus, wenn er auf dem ersten Heft steht:

<img src="../assets/startbild/schlafender-baum.svg" alt="Startbild: beide Lichterketten, dazu zwei rote Lichter in der zweiten Etage, links und in der Mitte, und ein grünes rechts in der dritten." width="264" height="358">

## Der Baum am Bildschirm

Ohne Baum geht es auch: Die Erweiterung gibt es in einer Fassung, die den Baum mitbringt. Er steht in VS Code neben
deinem Programm, mit denselben acht Schaltern und zwei Knöpfen wie der echte. Du stellst den Code des Tages mit der
Maus ein, drückst **Bestätigen**, und er antwortet mit Licht und Ton.

<img src="../assets/baum-am-bildschirm/schlafender-baum.png" alt="Ein Fenster von VS Code: links die Lösungsdatei eines Türchens, rechts der Baum am Bildschirm im Startbild dieses Hefts; darunter Stecker, acht Schalter und die Knöpfe Bestätigen und Note." width="720" height="369">

- **Windows:** [installieren-simulator-windows.cmd](https://github.com/tgd1975/pytree-adventskalender/releases/latest/download/installieren-simulator-windows.cmd)
- **Linux:** [installieren-simulator-ubuntu.sh](https://github.com/tgd1975/pytree-adventskalender/releases/latest/download/installieren-simulator-ubuntu.sh)
- **Mac:** [installieren-simulator-macos.sh](https://github.com/tgd1975/pytree-adventskalender/releases/latest/download/installieren-simulator-macos.sh)

Gestartet werden diese Installationsdateien wie die oben, nur mit diesen Dateinamen. Hast du die Werkstatt schon,
tauschen sie nur die Erweiterung; deine Lösungen und dein Fortschritt bleiben. Das Heft bringt sie als PDF
mit, am Tor der Werkstatt öffnet es der Knopf **Das Heft lesen**. Zurück zur Fassung ohne Baum geht es mit der Datei
von oben.

## Ein Blick in Türchen 12 – Die Keksdose

So sieht ein Türchen aus: ein Beispiel aus „Was du heute lernst“, darunter der erste Auftrag und daneben, was dein Programm dann ausgibt.

<div class="probe">
<pre>kerzen = [<span class="str">"rot"</span>, <span class="str">"grün"</span>, <span class="str">"gold"</span>]&#10;print(len(kerzen))   <span class="kom"># 3 – so viele Einträge</span>&#10;print(kerzen[0])     <span class="kom"># rot – der erste, wie bei Strings</span>&#10;print(kerzen[-1])    <span class="kom"># gold – der letzte (-1 zählt von hinten)</span></pre>
<div class="zwei"><p>Leg diese vier Sorten in genau dieser Reihenfolge in eine Liste <code>kekse</code>: <code>Vanillekipferl</code>, <code>Zimtsterne</code>, <code>Linzer Augen</code>, <code>Kokosbusserl</code>. Gib aus, wie viele Sorten es sind, welche die erste und welche die letzte ist:</p><pre class="aus">Sorten: 4&#10;Erste Sorte: Vanillekipferl&#10;Letzte Sorte: Kokosbusserl</pre></div>
</div>

## Mit einem Kind

Den Kalender gemeinsam mit einem Kind von 10 bis 14 machen: Das Elternheft sagt zu jedem Türchen auf einer halben Seite,
worum es geht, was ihr ohne Rechner dazu knobeln könnt und was hinter den häufigsten Fehlermeldungen steckt. Python
musst du dafür nicht können. Lösungen und Codes stehen nicht darin.

[Elternheft herunterladen (PDF, 16 Seiten A4)](elternheft.pdf?v=fd723740)

## Zum Weitergeben

Der Flyer zeigt auf einer Seite A4, was der schlafende Baum ist – zum Verschicken oder Ausdrucken.
Die Flyer der anderen Hefte stehen auf der [Startseite](../#flyer-zum-weitergeben).

<div class="flyer flyer-einzeln">
<a class="flyer-karte" href="../flyer/schlafender-baum.pdf?v=51d28788" download="flyer-schlafender-baum.pdf">
  <img src="../flyer/schlafender-baum.webp?v=51d28788" alt="" width="440" height="622" loading="lazy">
  <span class="flyer-name">Der schlafende Baum</span>
  <span class="flyer-art">PDF · eine Seite A4</span>
</a>
</div>

## Wenn etwas klemmt

Viele Antworten stehen schon unter [Häufige Fragen](FAQ.md). Klemmt etwas, ist etwas unklar oder hast du eine Idee, schreib auf GitHub ein
[Issue](https://github.com/tgd1975/pytree-adventskalender/issues/new/choose), so heißen dort die Meldungen.
