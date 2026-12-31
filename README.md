<p align="center">
  <img src="docs/readme/titel.jpg" alt="One More Ember: Der Held kämpft von selbst. Du entscheidest, wie weit er kommt." width="100%">
</p>

<p align="center">
  <a href="../../releases"><img src="docs/readme/badges/beta.svg" alt="Status: Early Beta"></a>
  <a href="../../releases"><img src="docs/readme/badges/plattformen.svg" alt="Pakete für Mac, Windows, Linux"></a>
  <a href="../../releases"><img src="docs/readme/badges/steamdeck.svg" alt="Paket für Steam Deck"></a>
  <a href="#steuerung"><img src="docs/readme/badges/controller.svg" alt="Steuerung: Maus, Tastatur, Controller"></a>
  <a href="https://kenney.nl"><img src="docs/readme/badges/kenney.svg" alt="Grafik und Sound: Kenney, CC0"></a>
</p>

**One More Ember** ist ein Rogue-like für Mac, Windows, Linux und Steam Deck, das auch ohne dich weiterläuft. Dein Held stürmt durch zufällige Dungeons und schlägt sich allein durch Zombies, Orks und Vampire. Du wählst den Weg, die Beute und die Segen. Stirbt er, bleibt dir das Gold, und der nächste Versuch beginnt stärker.

> **English:** One More Ember is a rogue-like that keeps going without you. Your hero fights on their own; you pick the path, the loot and the blessings. The game is fully playable in English. [Download the latest version](../../releases) for Mac, Windows, Linux or Steam Deck.

<p align="center">
  <img src="docs/readme/kampf.gif" alt="Der Held kämpft gegen die Bosse von Gruft, Friedhof, Finsterwald und Arena" width="720">
</p>

## Herunterladen

**[Zur neuesten Version](../../releases)**: Lade dort die Datei für dein System. Eine Installation ist nicht nötig, und zum Spielen brauchst du kein Internet.

| System | Datei | Erster Start |
| --- | --- | --- |
| Mac ab M1, macOS 13 oder neuer | `mac-apple-silicon.zip` | Entpacken und „One More Ember“ öffnen. Blockiert macOS den Start, unter Systemeinstellungen > Datenschutz & Sicherheit „Dennoch öffnen“ wählen. |
| Mac mit Intel, macOS 13 oder neuer | `mac-intel.zip` | Wie oben. |
| Windows 10 oder neuer, 64 Bit | `windows.zip` | Alles entpacken und `OneMoreEmber.exe` starten. Meldet sich SmartScreen, auf „Weitere Informationen“ und „Trotzdem ausführen“ klicken. |
| Linux, 64 Bit | `linux-steamdeck.tar.gz` | Entpacken und `OneMoreEmber` starten. Bricht der Start mit einer Sandbox-Meldung ab, hilft `./OneMoreEmber --no-sandbox`. |
| Steam Deck | `linux-steamdeck.tar.gz` | Im Desktop-Modus entpacken und `OneMoreEmber` in Steam als „Steam-fremdes Spiel“ hinzufügen. |

Die Warnungen auf Mac und Windows erscheinen, weil das Programm noch nicht bei Apple und Microsoft angemeldet ist.

<p align="center">
  <img src="docs/readme/hauptmenue.jpg" alt="Hauptmenü: Der Held sitzt am Lagerfeuer, daneben Dungeon, Kolosseum, Ewige Upgrades und Optionen" width="720">
</p>

## Vier Gebiete, vier Bosse

Alle zehn Ebenen ändert sich die Welt. Jedes Gebiet hat eine eigene Gefahr, und am Ende wartet ein Boss, an dem du nicht einfach vorbeikommst.

<table>
  <tr>
    <td width="50%"><img src="docs/readme/gebiet-gruft.jpg" alt="Kampf gegen den Gruftfürsten"></td>
    <td width="50%"><img src="docs/readme/gebiet-friedhof.jpg" alt="Kampf gegen den Friedhofswärter"></td>
  </tr>
  <tr>
    <td valign="top"><b>Gruft</b><br>Manche Skelette stehen noch einmal auf. Der Gruftfürst ruft Nachschub.</td>
    <td valign="top"><b>Friedhof</b><br>Mitten im Kampf öffnen sich Gräber. Der Friedhofswärter schickt dir Geister entgegen.</td>
  </tr>
  <tr>
    <td><img src="docs/readme/gebiet-wald.jpg" alt="Kampf gegen den Jäger im Finsterwald"></td>
    <td><img src="docs/readme/gebiet-arena.jpg" alt="Kampf gegen den Champion in der Arena"></td>
  </tr>
  <tr>
    <td valign="top"><b>Finsterwald</b><br>Vergiftete Pfeile schwächen deine Heilung. Der Jäger lässt sie als Hagel regnen.</td>
    <td valign="top"><b>Arena</b><br>Verwundete Gegner geraten in Raserei. Der Champion geht hinter seinem Schild in Deckung und stürmt dann los.</td>
  </tr>
</table>

Hast du alle vier geschafft, geht es von vorn los, nur härter.

## Kolosseum und Ereignisse

<table>
  <tr>
    <td width="50%"><img src="docs/readme/kolosseum.jpg" alt="Der Held im Kolosseum, umringt von einer Horde"></td>
    <td width="50%"><img src="docs/readme/haendler.jpg" alt="Der Händler bietet eine Rüstung, einen Ring und einen Heiltrank an"></td>
  </tr>
  <tr>
    <td valign="top"><b>Kolosseum</b><br>Fünf Wellen, eine Horde und ein Held, der jedes Mal bei null anfängt. Es öffnet sich, sobald du die Gruft hinter dir hast. Dein Lauf im Dungeon wartet solange auf dich.</td>
    <td valign="top"><b>Ereignisräume</b><br>Beim Händler kaufst du seltene Ware, auf mancher Truhe liegt ein Fluch, und der dunkle Altar will etwas von dir, bevor er etwas gibt.</td>
  </tr>
</table>

## Das entscheidest du

<table>
  <tr>
    <td width="50%"><img src="docs/readme/route.jpg" alt="Drei Räume zur Wahl: Lager, Kampf und Schrein"></td>
    <td width="50%"><img src="docs/readme/segen.jpg" alt="Drei Segen zur Wahl, mit Hinweisen, wozu sie passen"></td>
  </tr>
  <tr>
    <td valign="top"><b>Dein Weg</b><br>Kampf, Schatz, Lager, Schrein oder ein Ereignis: Nach jedem Raum bestimmst du, wohin es geht. Am Ende jeder Ebene steht ein Wächter.</td>
    <td valign="top"><b>Segen, die sich verstärken</b><br>Kritische Treffer legen Feuer, brennende Gegner explodieren, Brandschaden heilt dich. Die Karten zeigen dir, was zu deinem Helden passt.</td>
  </tr>
  <tr>
    <td><img src="docs/readme/skilltree.jpg" alt="Skilltree mit den Abteilungen Krieger, Schatten, Magier und Glück"></td>
    <td><img src="docs/readme/prestige.jpg" alt="Ewige Upgrades im Hauptmenü, bezahlt mit Glut"></td>
  </tr>
  <tr>
    <td valign="top"><b>Skilltree</b><br>Krieger, Schatten, Magier oder Glück: vier verzweigte Bäume, die deinen Helden stärken und seine Fähigkeiten ausbauen.</td>
    <td valign="top"><b>Ewige Upgrades</b><br>Kommst du nicht mehr weiter, startest du neu und tauschst den Fortschritt gegen Glut. Damit kaufst du im Hauptmenü Boni, die für immer gelten.</td>
  </tr>
</table>

Dazu kommen:

- **Sechs Fähigkeiten**, vom Feuerball bis zum Schildstoß. Der Held setzt sie selbst ein, und je tiefer du kommst, desto mehr davon sind gleichzeitig aktiv.
- **Beute in fünf Seltenheiten**, von gewöhnlich bis legendär. Ausgerüstete Waffen und Rüstungen siehst du am Helden.
- **Upgrades für dein Gold**, das auch hereinkommt, während du weg bist.
- **Deutsch und Englisch**, umschaltbar in den Optionen.
- **Autopilot**, der auch Weg und Belohnungen wählt, wenn du nur zuschauen willst.

## Steuerung

| Aktion | Tastatur | Controller (Xbox) |
| --- | --- | --- |
| Weg, Beute oder Segen wählen | <kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> | Steuerkreuz und <kbd>A</kbd> |
| Autopilot an oder aus | <kbd>A</kbd> | <kbd>X</kbd> |
| Spieltempo wechseln | <kbd>T</kbd> | Ansicht-Taste |
| Menü öffnen | per Maus | <kbd>Y</kbd> |
| Fenster schließen | <kbd>Esc</kbd> | <kbd>B</kbd> |
| Vollbild | <kbd>F11</kbd> oder <kbd>Alt</kbd> + <kbd>Enter</kbd> | in den Optionen |

Alles geht auch mit der Maus. Gespeichert wird automatisch auf deinem Rechner.

## Gut zu wissen

- Das Spiel ist eine **Early Beta**. Balance und Inhalte ändern sich noch.
- Ausprobiert ist es bisher auf Macs ab M1 und unter Linux. Windows, Intel-Macs und ein echtes Steam Deck fehlen noch. Wenn es bei dir hakt, [sag Bescheid](../../issues).
- Neue Versionen lädst du hier herunter. Dein Spielstand bleibt dabei erhalten.

## Dank

Modelle, Klänge und Musik stammen von [Kenney](https://kenney.nl) und sind gemeinfrei (CC0).
