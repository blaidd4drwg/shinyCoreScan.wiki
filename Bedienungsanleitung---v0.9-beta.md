# shinyCoreScan

*Diese deutschsprachige Bedienungsanleitung bezieht sich auf shinyCoreScan v0.9-beta*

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

* The `diagnostics mode` control offers three different modes.

  * `Element spectra (cps)`: Shows all available elements with their respective specta using cps (counts per second). Useful to get a first overview of the data.
  * `Relative standard deviation`: Shows the computed relative standard deviation in percent (relative to cps). This is particularly useful to see elements with high noise (relative standard deviation high in whole spectrum) and to detect outliers (either only for specific elements or in all elements).
  * `Goodness of fit`: Shows the goodness of the fit (Chi square value) that was reached when the XRF model was fitted to the spectrum. Lower is better, ideally below 5-10. High values/noise suggest a problem with peak deconvolution (e.g. overlapping XRF absorption lines), sharp peaks suggest problems with a measurement or gaps in the surface of the core.

* `Y min` and `Y max` can be used to change the range of the Y axis for each plot facet.
*  `X limits` does the same for the X axis.
*  `|σ rel| median spectrum threshold` allows to mark all elements that have an absolute relative standard deviation with a median (over the whole spectrum) above the given value. A good way to see all noisy elements at once.
*  `σ rel horizontal line` can be used to draw a line in the relative standard deviation plot to see high values more clearly.
*  `χ2 horizontal line` can be used to draw a line in the goodness of fit plot to see high values more clearly.

2. Second column: Cleaning/excluding data

* `Include/Exclude elements` allows to exclude elements that have noisy spectra or are not of concern. You should generally exclude elements with spectra that are not trustworthy (e.g. poor goodness of fit and high errors).
* To exclude depths, you can draw a rectangle around points to exclude with the crosshair cursor (+) and then press the button `Remove points`. Excluded depths are removed for every element of a core (section)!
* To include **all** previously excluded depths, i.e. to reset the settings, use `Reset current core`.

**Warning**: If you switch from one core (section) to another one, the excluded depths and elements will be reset, if they already exist. It is thus a good idea to process the core sections in order.

![Diagnostics page - excluded elements](https://github.com/blaidd4drwg/shinyCoreScan/blob/master/README_files/shinyCoreScan_diagnostics_excluded.png)
*Screenshot showing data cleaning for core MI18-L8-A. The elements Ar, Hg and U were excluded and an outlier in the spectrum of Y was marked with a box, ready to be removed.*

Once you are done with data inspection and cleaning, you can proceed to the next pages of shinyCoreScan.
