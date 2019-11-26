# shinyCoreScan

* Diese deutschsprachige Bedienungsanleitung bezieht sich auf shinyCoreScan v0.9-beta*

shinyCoreScan ist eine Web-App, die in R unter Verwendung des Pakets Shiny geschrieben wurde und die Avaatech XRF Corescanner-Dateien (bAXIL batch csv-Dateien) verarbeitet und welche es erlaubt, die XRF-Daten zu überprüfen, validieren, säubern und visualisieren.

## Grundlegendes

Du kannst shinyCoreScan entweder lokal auf deinem Rechner mit einem [Release](https://github.com/blaidd4drwg/shinyCoreScan/releases) von der github Projekt-Seite laufen lassen, oder die bereits existierende Web-App auf [shinyapps.io](https://surfsedi.shinyapps.io/shinycorescan/) verwenden. Die zwei Versionen sind nicht notwendigerweise identisch.

### Voraussetzungen für die lokale Benutzung

Für eine lokale Benutzung der Web-App benötigst du eine aktuelle [GNU R installation](https://www.r-project.org/) und idealerweise auch [RStudio](https://rstudio.com/). Zusätzlich benötigt shinyCoreScan die Installation folgender Pakete auf dem System (diese sind in der Datei `global.R` aufgeführt):

```
library(shiny)
library(shinyjqui)
library(shinyjs)
library(reactlog)
library(shinyalert)
library(DT)
library(shinyWidgets)
library(shinycssloaders)
library(shiny.info)
library(readr)
library(tidyr)
library(dplyr)
library(ggplot2)
library(stringr)
library(viridis)
library(purrr)
library(tibble)
library(DT)
```

## shinyCoreScan verwenden

shinyCoreScan ist auf verschiedene Unterseiten verteilt: Import, Diagnostics, Plotting etc. Das Verwenden der Diagnostics-Seite ist zur Überprüfung und ggf. "Reinigung" der Daten ist nicht erforderlich, aber empfohlen.

### Import-Seite

Die Import-Seite `import` erlaubt dem Benutzer den Import seiner/ihrer XRF Corescanner-Dateien (bAXIL batch csv-Dateien). Jede Datei sollte nur die Daten eines einzigen Kerns (oder einer Kern-Sektion) enthalten. Falls der Import fehlschlägt, überprüfe, ob es bei den Spektrum-Dateien Duplikate gibt (spe-Dateien, die von der bAXIL XRF-Scan-Software erstellt wurden).

![Import-Seite zu Beginn](https://github.com/blaidd4drwg/shinyCoreScan/blob/master/README_files/shinyCoreScan_import_init.png)

Während des Imports werden die XRF-Daten aus den geladenen Dateien umstrukturiert und gesäubert:
* Der Versatz (Offset) zu Beginn jedes Kerns (welcher vom Versatz/Step in der Scan-Software eingestellt wurde, z.B. um Stopfmaterial/Blumenkäse zu Beginn zu überspringen) wird entfernt, das heisst, dass die Tiefe genullt wird. Um allerdings später ggf. Kern-Sektionen zu einem Langkern (longcore) zusammenzuschliessen, muss ein Wert von 1 mm wieder addiert werden. In der Praxis sollte dies keine Probleme bereiten.
* Falls verschiedene Elemente bei verschiedenen Spannungen gemessen wurden (z.B. dasselbe Element bei 10 kV und 30 kV in den resp. Modellen aufgeführt sind), so wird die Elementspur mit dem schwächeren Signal (d.h. counts/Area) entfernt. Dadurch wird sichergestellt, dass bei folgenden Datentransformationen eine notwendige Eineindeutigkeit bewahrt wird.
* Die Rhodium-Elementspuren werden entfernt, da diese eine zusätzliche Variable benötigen würden, um die Art des Spektrums aufzuzeichnen (inkohärent vs. kohärent) und diese Information vom Author kaum benötigt wird.
* Wiederholte Messungen werden entfernt, da die Auswertung dieser schwierig ist, insbesondere da diese normalerweise nur in bestimmten Intervallen gemacht werden und die bAXIL batch-Dateien bereits statistische Informationen für die gemessenen Werte aufweisen (Standardabweichungen von Area und cps über die Messzeit).

Import und Verarbeitung der XRF-Dateien kann eine kurze Weile dauern. Nachdem der Import beendet ist (Fortschrittsbalken verschwindet), können die Daten weiter verarbeitet werden. Du kannst `concatenate core sections` oben links wählen, wenn die Dateien einen Langkern bilden und die Benennung einem gewissen Schema folgt (RegEx-Regel zur Bestimmung des Langkern-Namens):

```
.+(?=\\W[[:alpha:]]+)
```

Das bedeutet, dass der Name des Langkerns (z.B. MI18-L8) von einem Sonderzeichen gefolgt wird (z.B. Bindestrich oder Unterstrich) und dann von einem oder mehreren lateinischen Buchstaben (auf- oder absteigend, für jede Sektion) gefolgt wird. Beispielsweise wären MI18-L8-A ... MI18-L8-E gültige Namen für einen Langkern.

Falls `concatenate core sections` ausgewählt wird mit aufsteigender (ascending) oder absteigender (descending; Standard) Sortierung der Sektionen, so kann ein Element für die Vorschau des Spektrums links im Panel ausgewählt werden. Das Spektrum wird dann über die gesamte (zusammengesetzte) Tiefe `z` des Langkerns gezeichnet. Eine Tabelle zeigt Informationen über die Länge jede Sektion an, die dazugehörige `SectionID`, den Namen des Langkerns und die absolute Länge/Tiefe `z`. Dieser Modus muss gewählt werden, um auf der Plotting-Seite Langkerne zu visualisieren.

![Import-Seite für zusammengesetzten Langkern](https://github.com/blaidd4drwg/shinyCoreScan/blob/master/README_files/shinyCoreScan_import_longcore.png)

### Diagnostik-Seite

Die Diagnostik-Seite wird verwendet, um die XRF-Daten zu inspizieren und ggf. zu säubern, das heisst, um Ausreisser und sonstige fehlerhafte Daten zu entfernen.

![Diagnostik-Seite - Spektren](https://github.com/blaidd4drwg/shinyCoreScan/blob/master/README_files/shinyCoreScan_diagnostics_spectra.png)

Die Diagnostik wird für jeden Kern (oder Kern-Sektion) unabhängig gemacht, die `CoreID` (der Name des Kerns) kann links oben geändert werden. Änderungen an den Daten werden automatisch angewendet und gespeichert.

Unterhalb des Plot-Begrenzung befinden sich verschiedene Steuerelemente, die die Verarbeitung und Darstellung der Daten beeinflussen.

![Diagnostik-Seite - Steuerelemente](https://github.com/blaidd4drwg/shinyCoreScan/blob/master/README_files/shinyCoreScan_diagnostics_controls.png)

1. Erste Spalte: Plot-Optionen

* Das `diagnostics mode` Steuerelement erlaubt die Wahl eines von drei verschiedenen Modi.

  * `Element spectra (cps)`: Zeigt alle verfügbaren Elemente mit den jeweiligen Spektren mit cps (counts per second) an. Nützlich, um einen ersten Überblick über die Daten zu erhalten.
  * `Relative standard deviation`: Zeigt die berechnete relative Standardabweichung in Prozent (relativ zu cps). Besonders nützlich um Elemente mit hohem Rauschen (hohe relative Standardabweichung über die gesamte Kernlänge) und solche mit Ausreissern (scharfe Peaks, entweder nur bei einzelnen Elementen oder bei allen Elementen) zu finden.
  * `Goodness of fit`: Zeigt die Resultate des Chi-Quadrat-Anpassungstest, welche beim Fit/Anpassung des XRF-Modells zu den XRF-Spektren errechnet wurden. Tiefer ist besser, idealerweise unter 5-10. Hohe Werte/Rauschen deuten auf ein Problem mit der Peak-Dekonvolution hin (z.B. durch überlappende XRF-Absorptionslinien), scharfe Peaks deuten auf eine Problem mit der Messung oder Lücken/Löcher in der Oberfläche des Kerns.

* `Y min` und `Y max` können dazu benutzt werden, um die Y-Achsenlimite für jeden Plot festzulegen. 
*  `X limits` tut dasselbe für die X-Achsen.
*  `|σ rel| median spectrum threshold` erlaubt es, alle Elemente zu markieren, die im Median eine absolute relative Standardabweichung (über die gesamte Kernlänge gesehen) über einem gegebenen Wert aufweisen. Dies ist eine gute Möglichkeit, um alle "verrauschten" Elemente auf einmal zu sehen.
*  `σ rel horizontal line` kann dazu benutzt werden, um eine rote waagrechte Linie im rel. Standardabweichungs-Plot zu zeichen (als Mittel um hohe Werte sichtbarer zu machen).
*  `χ2 horizontal line` kann dazu verwendet werden, um eine horizontale Linie im Chi-Quadrat-Anpassungs-Plot zu zeichnen und um dadurch hohe Werte sichtbarer zu machen.

2. Zweite Spalte: Säubern und Ausschliessen von Daten

* `Include/Exclude elements` erlaubt das Ausschliessen von (unwichtigen) Elementen mit einem verrauschten Spektrum. Generell sollten unglaubwürdige Spektren verworfen werden (z.B. solche mit hohen Chi-Quadrat-Werten und hohen Standardabweichungen/Fehlern).
* Um einzelne (oder eine Gruppe) Messpunkte/Tiefen für jedes Element des betreffenden Kerns (Sektion) auszuschliessen, kannst du ein mit der Maus und dem Kreuz-Mauszeiger auf den Spektren Datenpunkte mit einem Rechteck markieren und dann mit dem Knopf `Remove points` ausschliessen.
* Um **alle** zuvor ausgeschlossenen Tiefen eines bestimmten Kerns wieder einzuschliessen, wähle `Reset current core`.

**Achtung**: Wenn du von einem Kern (oder Kernsektion) zu einem anderen wechselt, werden die ausgeschlossenen Daten (sowohl Messpunkte, als auch Elemente) zurückgesetzt, wenn diese bereits existierten. Es ist daher sinnvoll, die Kerne der Reihe nach zu verarbeiten.

![Diagnostik-Seite - ausgeschlossene Elemente](https://github.com/blaidd4drwg/shinyCoreScan/blob/master/README_files/shinyCoreScan_diagnostics_excluded.png)
*Bildschirmaufnahme, welche die Daten-Säuberung für den Kern MI18-L8-A zeigt. Die Elemente Ar, Hg und U wurden ausgeschlossen und ein Ausreisser im Spektrum von Y wurde mit einer Box markiert und ist bereit für die Entfernung.*

Sobald du die Sichtung der Daten und die Säuberung derselben abgeschlossen hast, kannst du auf die nächsten Seiten der Web-App gehen.

### Plot-Seite

Auf der Plot-Seite kannst du zurzeit zwischen drei verschiedenen Modi wählen (Auswahlbox links oben) um Daten des Corescanners zu berechnen und zeichnen:

* `1 Core (Section) - X Elements` (1 Kern/Sektion - X Elemente) ist der Standardmodus und erlaubt die Berechnung von Elementproxies und zudem das Hinzufügen zusätzlicher Spuren (von Messungen wie ICP-OES, Wassergehalt, TC/TIC/TOC-Gehalt etc.) um eine Auswahl all dieser für einen Kern (oder Sektion) zu zeichnen.


![Plotting-Seite - 1 Kern (Sektion) - X Elemente](https://github.com/blaidd4drwg/shinyCoreScan/blob/master/README_files/shinyCoreScan_plotting_1cXe.png)

> Voraussetzungen für zusätzliche Spuren: Die zu hochladenden Dateien müssen gültige csv-Dateien sein, die mit einem Semikolon (;) unterteilt sind - das ist die Standardeinstellung für csv-Dateien, die aus Microsoft Excel heraus exportiert wurden. Die erste Spalte muss dabei "Depth" genannt sein und die Probentiefe in Zentimeter enthalten. Die Spaltenüberschriften der übrigen Spalten werden als Variablennamen interpretiert (siehe Bildschirmaufnahme oben).

* `X Cores (Sections) - 1 Element` ist ein alternative Modus, welcher den Vergleich verschiedener Kerne oder Sektionen für ein bestimmtes Element (oder Element-Verhältnis) erlaubt. In diesem Modus können keine zusätzlichen Spuren hinzugefügt werden.

![Plotting-Seite - X Kerne (Sektionen) - 1 Element](https://github.com/blaidd4drwg/shinyCoreScan/blob/master/README_files/shinyCoreScan_plotting_Xc1e.png)

* `Longcore` ist eine Option, die nur zur Auswahl steht, wenn es sich beim Kern um einen gültigen Langkern handelt und die Option `concatenate core sections` auf der Import-Seite gewählt wurde. In diesem Modus können verschiedene Elemente (und Element-Verhältnisse) für den gesamten Langkern geplottet werden. Die Sektionen des Langkerns sind mit verschiedenen Farben markiert.

![Plotting-Seite - Langkern](https://github.com/blaidd4drwg/shinyCoreScan/blob/master/README_files/shinyCoreScan_plotting_longcore.png)

Die Steuerelemente unterhalb des Plot-Bereichs erlauben die Berechnung von Proxies/Elementverhältnissen und das Hochladen zusätzlicher Spuren. Die berechneten Spuren können dann ausgewählt werden und ein Neu-Zeichnen des Plots kann mit dem Knopf `(Re)draw plot` ausgelöst werden. Darüberhinaus kann der Plot-Stil geändert werden und der zuletzt gezeichnete Plot heruntergeladen werden.

![Plotting-Seite - Steuerelemente](https://github.com/blaidd4drwg/shinyCoreScan/blob/master/README_files/shinyCoreScan_plotting_controls.png)
