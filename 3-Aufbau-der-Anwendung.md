Die Hauptansicht der Anwendung besteht aus einem Auswahlmenü im oberen Teil und einem Arbeitsbereich im unteren Teil. Je nach Auswahl im Auswahlmenü wird im Arbeitsbereich eine andere Ansicht angezeigt.

<p align="center">
  <img src="img/main_view.png" width="80%" />
  <br>
  <strong>Abbildung 1: Hauptansicht der Anwendung</strong>
</p>

Das Auswahlmenü enthält die Punkte IRPopt, Stammdaten, Zeitreihenanzeige, GDX und Dokumentation.

# IRPopt

Die IRPopt-Hauptansicht besteht aus einer Elementauswahl in einer Baumstruktur und einer Arbeitsfäche ?? <!-- TODO: Was ist das genau? -->
Im folgenden sind die einzelnen Elemente der Hauptansicht genauer beschrieben.

<!-- TODO: Besserer Screenshot mit Eingaben und Ergebnisse Reiter -->
<p align="center">
  <img src="img/irpopt_main_view.png" width="80%" />
  <br>
  <strong>Abbildung 2: Ansicht im IRPopt</strong>
</p>

## Baumansicht

In der Baumansicht werden verschiedene Kategorien zu einem initialen Jahr und ggf. verschiedenen Stützjahren angezeigt. Besitzt ein Element weitere Unterkategorien können diese, durch Klicken auf das Symbol des Elements, aufgeklappt werden. Das aktuell ausgewählte Element ist blau hervorgehoben.

<p align="center">
  <img src="img/tree_view.png" width="80%" />
  <br>
  <strong>Abbildung 3: Baumansicht</strong>
</p>

Über der Elementauswahl befinden sich sieben verschiedene Buttons.

<p align="center">
  <img src="img/input_icons.png" width="50%" />
  <br>
  <strong>Abbildung 4: Buttons der Baumansicht</strong>
</p>

Die Funktionen der Buttons sind im folgenden erklärt.

| Button | Funktion | Beschreibung |
|---|---|---|
| <img src="img/input_icons_filter.png"> | Filter | Mit dem Filter-Button kann die Baumansicht nach bestimmten Begriffen gefiltert werden. Dazu wird nach dem Drücken des Filter-Buttons eine Eingabezeile geöffnet. Dort können Begriffe eingegeben werden. <br><center><img src="img/input_icons_filter_open.png"><br><strong> Abbildung 4.1: Filterauswahl</strong></center><br> Durch Drücken der Enter-Taste wird der eingegebene Begriff am Anfang der Eingabezeile angezeigt. <br><center><img src="img/input_icons_filter_open_used.png"><br><strong> Abbildung 4.2: Ein Filter ausgewählt</strong></center><br> Optional können nun weitere Begriffe eingegeben und jeweils mit drücken der Enter-Taste der Liste der Filterwörter hinzugefügt werden. <br><center><img src="img/input_icons_filter_open_used_multiple.png"><br><strong> Abbildung 4.3: Mehrere Filter ausgewählt</strong></center><br> Durch drücken des ✖-Symbols bei einem Begriff, kann dieser wieder entfernt werden. |
| <img src="img/input_icons_expand.png">  | Alles Ausklappen | Mit dem "Alles Ausklappen"-Button können alle Unterpunkte der Baumansicht ausgeklappt werden. |
| <img src="img/input_icons_contract.png">  | Alles Einklappen | Mit dem "Alles Einklappen"-Button können alle Unterpunkte der Baumansicht eingeklappt werden. |
| <img src="img/input_icons_save.png">  | Speichern | Mit dem Speichern-Button kann das aktuelle Szenario als JSON-Datei heruntergeladen werden. |
| <img src="img/input_icons_load.png">  | Laden | Mit dem Laden-Button kann ein Szenario im JSON-Format in die Anwendung geladen werden. Dabei wird das aktuelle Szenario nicht automatisch gespeichert und Änderungen gehen verloren. |
| <img src="img/input_icons_add.png">  | Neues Stützjahr | Mit dem "Neues Stützjahr"-Button kann ein neues Stürzjahr dem aktuelle Szenario hinzugefügt werden. |
| <img src="img/input_icons_remove.png">  | Stützjahr löschen | Mit dem "Stützjahr löschen"-Button kann das aktuell ausgewählte Stützjahr gelöscht werden. |

<center>
  <strong>Tabelle 1: Beschreibung der Buttons der Baumansicht</strong>
</center>

## Eingaben IRPopt

Über das Seitenmenü können pro Jahr verschiedene Kategorien ausgewählt werden. Da nicht alle Kategorien für jedes Stützjahr konfiguriert werden müssen, sind diese nur im initialen Jahr vorhanden und nicht bei den Stützjahren.

Bei den Eingaben gibt es verschiedene Oberfächenelemente, wie Buttons Eingabefelder oder Diagramme, die in einzelnen Kategorien immer wieder vorkommen. Daher ist die Grundfunktion dieser Elemente, und wie man sie ändern kann, im folgenden erklärt.

### Ja-/Nein-Eingabefeld

Über das Ja-/Nein-Eingabefeld kann mittels einer Checkbox ein boolescher Wert gesetzt werden. Durch Anklicken des Ja- bzw. Nein-Wertes wird die Checkbox eingeblendet und kann entsprechend verändert werden. Danach wird diese wieder ausgeblendet und nur noch der Ja- bzw. Nein-Wert angezeigt.

<p align="center">
  <img src="img/yes_no_procedure.png" width="50%" />
  <br>
  <strong>Abbildung 5: Beispiel Ablauf Ja/Nein-Auswahl</strong>
</p>

### Text-Eingabefeld

Im Text-Eingabefeld kann ein beliebiger Text bestehend aus Buchstaben, Zahlen und Unterstrich eingegeben werden. Sonderzeichen und Leerzeichen sind nicht erlaubt. Durch klicken auf den Text wird ein Eingabegeld angezeigt, in den Text eingeben, bzw vorhandener Text gelöscht werden kann. Durch drücken der Enter-Taste oder des Buttons mit dem ✓-Symbols wird die Eingabe gespeichert. Durch drücken der Esc-Taste, des Button mit dem ✖-Symbols oder durch klicken ausserhalb des Eingabefeldes wird die Eingabe abgebrochen und der vorherige Wert wieder hergestellt.

<p align="center">
  <img src="img/text_input_example.png"" width="50%" />
  <br>
  <strong>Abbildung 6: Text-Eingabefeld</strong>
</p>

### Dropdown-Eingabefeld

Im Dropdown-Eingabefeld ist die Auswahl der Einträge bereits festgelegt. Durch klicken auf den Text wird das Menü und zwei Buttons eingeblendet. Aus dem Menü kann nun ein Eintrag ausgewählt werden. Mittels des ✓-Buttons wird die Auswahl übernommen und mittels des ✖-Buttons verworfen.

<p align="center">
  <img src="img/dropdown_example.png"" width="50%" />
  <br>
  <strong>Abbildung 7: Dropdown-Auswahl</strong>
</p>

### Zahlenwert-Eingabefeld

In das Zahlwert-Eingabefeld können ganze Zahlen oder Dezimalzahlen eingeben werden. Dies ist anhängig von dem jeweiligen Eingabefeld. Eventuell vorhanden Einheiten (z.B. MWh/a) werden nach der Eingabe automatisch hinzugefügt. Die Eingabe erfolgt analog zur Eingabe in ein Text-Eingabefeld.

<p align="center">
  <img src="img/number_field.png"" width="20%" />
  <br>
  <strong>Abbildung 8: Zahlenwert-Eingabefeld</strong>
</p>

Hinter dem Eingabefeld befinden sich zwei Buttons. Deren Funktion ist im folgenden erklärt.

| Icon | Funktion | Beschreibung |
|---|---|---|
| <img src="img/input_button_stammdaten.png"> | Zahlenwerte aus Stammdaten laden | Durch das Drücken des Buttons wird ein neues Fenster geöffnet, in dem ein Stammdatum ausgewählt werden kann. <br><center><img src="img/input_stammdaten_window.png"><br><strong> Abbildung 8.1: Fenster Zahlenwerte aus Stammdaten laden</strong></center><br> Über eine Zahlenwert wird die Anzahl der vorhandenen und zum Eingabefeld kompatiblen Stammdaten angezeigt. Darunter befindet sich ein Eingabefeld, indem das Stammdatum mittels seines Namens ausgewählt werden kann. Durch klicken in das Eingabefeld wird ein Dropdown eingeblendet mit allen verfügbaren und kompatiblen Stammdaten. Durch eintippen von Zeichen kann die Auswahl eingeschränkt werden. Durch Auswahl eines Stammdatum wird dieses in das Eingabefeld eingefügt. Mit einem Klick auf das ✖-Symbol hinter dem Namen kann die Eingabe wieder entfernt werden. Unterhalb des Eingabefeldes befindet sich ein Dropdown-Menü, aus dem ein Szenario ausgewählt werden kann. Mit dem Hinzufügen-Button kann die aktuelle Auswahl übernommen oder mittels des Abbrechen-Buttons verworfen werden. |
| <img src="img/input_button_sensitivity.png"> | Sensitivität festlegen | Durch das Drücken des Buttons wird ein neues Fenster geöffnet, in dem die Sensitivität für eine Sensitivitätsanalyse festgelegt werden kann. <br><center><img src="img/input_sensitivity_window.png"><br><strong> Abbildung 8.2: Fenster Sensitivität festlegen</strong></center><br> Über zwei Eingabefelder kann die Sensitivität mittels Start- und Endwert festgelegt werden. Mittels zwei Radio-buttons kann die Art angegeben werden, wie die Sensitivität mit dem Ausgangswert verrechnet wird. Zur Auswahl stehen Multiplikation und Addition. Mittels "Wertebereich setzen"-Button wird der Wertebereich für die Sensitivität festgelegt. Mittels Abbrechen-Button werden die Einstellungen verworfen. |

<strong>Tabelle 2: Beschreibung der Buttons des Zahlwert-Eingabefelds</strong>
</center>

### Zeitreihen-Eingabefeld

Im Zeitreihen-Eingabefeld können Zeitreihen eingeben und in einem Diagramm dargestellt werden.

<p align="center">
  <img src="img/text_input_example.png"" width="50%" />
  <br>
  <strong>Abbildung 9: Zeitreihen-Eingabefeld</strong>
</p>

Im rechten oberen Bereich des Diagramms befinden sich zwei Buttons. Ihre Funktion ist im folgenden erklärt.

| Icon | Funktion | Beschreibung |
|---|---|---|
| <img src="img/timeseries_display_2D_aggregation_icon.png"> | Aggregation | Mit dem Aggregations-Button können verschiedene Aggregierungen ausgewählt werden. Dadurch wird das Diagramm angepasst. Dazu wird nach klicken des Icons ein Dropdown-Menü eingeblendet. <br><center><img src="img/timeseries_display_aggregation.png"><br><strong> Abbildung 9.1: Aggregation</strong></center><br> Über das Dropdown-Menü können die folgenden Aggregationen ausgewählt werden: <ul><li>keine Aggregation</li><li>Summe</li><li>Durchschnitt</li><li>Perzentil 10% | 50% | 90%</li><li>Perzentil 25% | 50% | 75%</li><li>Perzentil 20% | 70% | 90%</li></ul> |
| <img src="img/timeseries_display_2D_save_icon.png">  | Speichern | Das Diagramm kann mittels dieses Buttons gespeichert werden. Dazu wird ein PNG-Bild heruntergeladen. |

<center>
  <strong>Tabelle 3: Beschreibung der Buttons des Diagramms</strong>
</center>

Hinter dem Diagramm des Zeitreihen-Eingabefelds sind weitere Buttons vorhanden. Im Folgenden ist ihre Funktion beschrieben.

| Icon | Funktion | Beschreibung |
|---|---|---|
| <img src="img/input_button_stammdaten.png"> | Zeitreihe aus Stammdaten laden | Selbe Funktion wie bei Zahlenwert-Eingabefeld. |
| <img src="img/input_button_excel.png"> | Datensatz aus Excel kopieren | Ermöglicht das kopieren eines Datensatzes aus einer Tabellekalkulation. <br><center><img src="img/input_excel_window.png"><br><strong><br> Abbildung 9.1: Aggregation</strong></center><br> Um die Daten aus der Tabellekalkulation zu kopieren, klickt man mit der rechten Maustaste in der Tabellekalkulation auf den Kopf der zu kopierenden Spalte und wählt kopieren aus. Nun löscht man im Fenster "Zeitreihe bearbeiten" im Dateneingabefeld alle werte und fügt mittels Rechtklick und der Auswahl einfügen im Kontextmenü die Daten ein. Haben die Daten nicht die korrekte Länge, wird die in einem Informationsblock mitgeteilt. Mittels des Annehmen-Buttons werden die eingefügten Daten übernommen. Mit dem Abbrechen-Button werden sie verworfen. Die Daten können über den "CSV herunterladen"-Button als eine CSV-Datei heruntergeladen und gespeichert werden. |
| <img src="img/input_button_set_0.png"> | Datensatz auf 0 setzen | Setzt alle Werte der Zeitreihe auf 0. |
| <img src="img/input_button_sensitivity.png"> | Sensitivität festlegen | Selbe Funktion wie bei Zahlenwert-Eingabefeld. |

<center>
  <strong>Tabelle 3: Beschreibung der Buttons des Zeitreihen-Diagramms</strong>
</center>

### Pin-Button

Manchmal kann es hilfreich sein, eine Ansicht schnell wieder öffnen zu können, ohne sie erst im Seitenmenü zu suchen. Deshalb kann mit dem Pin-Button in der aktuelle Ansicht, diese Ansicht an das Seitenmenü angeheftet werden. Im Seitenmenü befindet sich ebenfalls ein solcher Pin-Button. Über diesen kann die angeheftete Ansicht direkt im Seitenmenü betrachtet und verändert werden.

<p align="center">
  <img src="img/pin_button.png"" width="10%" />
  <br>
  <strong>Abbildung 10: Pin-Button</strong>
</p>

### Darstellung umschalten

Wenn in einer Komponente mehrere Objekte vom selben Typ erstellt werden können, dann gibt es verschiedene Arten wie diese dargestellt werden können. Mittels eines Button kann zwischen diesen unterschiedlichen Darstellungen gewechselt werden.

<p align="center">
  <img src="img/view_button.png"" width="15%" />
  <br>
  <strong>Abbildung 11: Button zum Umschalten der Darstellung</strong>
</p>

Dabei stehen eine Tab-Ansicht, eine doppelte Tab-Ansicht und eine Tabellenansicht zur Verfügung.

<p align="center">
  <img src="img/tab_view.png"" width="80%" />
  <br>
  <strong>Abbildung 12: Tab-Ansicht</strong>
</p>

In der Tab-Ansicht werden die verschiedene Objekte des selben Typs in unterschiedlichen Tabs dargestellt. Sie eignet sich, wenn die einzelnen Objekte unabhängig von einander konfiguriert werden.

<p align="center">
  <img src="img/side_by_side_view.png"" width="80%" />
  <br>
  <strong>Abbildung 13: Doppelte Tab-Ansicht</strong>
</p>

Die doppelte Tab-Ansicht stellt alle Tabs zweimal nebeneinander dar. Sie ist hilfreich, wenn man zwei Objekte mit einander vergleichen oder ein Objekt in Abhängigkeit von einem anderen konfigurieren möchte.

<p align="center">
  <img src="img/table_view.png"" width="80%" />
  <br>
  <strong>Abbildung 14: Tabellenansicht</strong>
</p>

Die Tabellenansicht stellt alle Objekte in einer Tabelle dar. Sie eignet sich, wenn man wenige Objekte barbeiten und sie mit einander vergleichen möchte. Wenn man sehr viele Objekte erstellt, dann ist sie ungeeignet, da man nach links oder rechts scrollen muss, um alle Einträge zu sehen.

## Jahr

Da sich für verschiedene Länder einzelne Parameter unterscheiden können, kann an dieser Stelle ausgewählt werden, für welches Land die Optimierung berechnet werden soll. Zur Auswahl stehen Deutschland und Schweiz. Bei der Auswahl eines Landes, wird automatisch das andere Land abgewählt.
## Prosumer

Über die Auswahl Prosumer können verschiedene Kundengruppen erstellt und Einstellungen zu diesen gemacht werden. Dafür gibt es die folgenden Einstellungen.

| Einstellung | Beschreibung |
|---|---|
| Bezeichner | Benennt die Kundengruppe mit einem einzigartigen Bezeichner. |
| Kundenzahl pro Kundengruppe | Legt fest, wieviele Kunden sich in der Kundengruppe befinden. |
| Unternehmereigenschaft | ? |
| Relatives Wachstum der Kundengruppe pro Jahr | Legt fest, um wieviel die Kundengruppe pro Jahr wächst. Als Werte können Zahlen von 0 bis 1 ausgewählt werden. |
| Absolutes Wachstum der Kundengruppe pro Jahr (a0 - a19) | An dieser Stelle kann das absolute Wachstum der Kundengruppe für den nächsten 20 Jahre festgelegt werden. |

<center>
  <strong>Tabelle 3: Beschreibung der Einstellungen für Prosumer</strong>
</center>

## Komponenten

Im Menüpunkt Komponenten könnnen in den Unterkategorien die in der Optimierung enthaltenen Technologien (Verbraucher-, Speicher-, Erzeugungs-, Übertragungs- und Leistungsmessungstechnologien) erstellt und bearbeitet werden. Dabei können verschiedene Energieträger (Strom, Wärme, Erdgas, Kälte, Chlor und Wasserstoff) ausgewählt werden.

### Verbrauchertechnologien

Für die verschiedenen Verbrauchertechnologien können verschiedene Lasten, Energiesystematiken, Hoheitsystematiken, Endkundentarife und Geschäftsfeltarife bestimmt werden.

#### Strom-Verbrauchertechnologie

An dieser Stelle können elektrische Lasten erstellt, bearbeitet oder gelöscht werden. Weiterhin können die Zuflüsse für die einzelnen elektrische Lasten eingestellt, sowie Hoheitssystematik bestimmt und Endkunden- und Geschäftsfeldtarife gesetzt werden.

##### Elektrische Lasten

Für die verschiedenen elektrischen Lasten werden hier unterschiedliche Reiter erstellt. In jedem dieser Reiter kann eine elektrische Last konfiguriert werden. Die folgenden Einstellungen sind dabei möglich.

| Einstellung | Beschreibung |
|---|---|
| Bezeichner | Ein eindeutiges Label für die jeweilige Last. |
| Verwendung im Modell | Legt fest, ob die elektrische Last im Modell berücksichtigt werden soll. |
| Skalierung Stromlast | Gibt an, ob die elektrische Last auf die Anzahl der Mitglieder der ihr zugeordnetet Prosumergruppe skaliert werden soll. |
| Elektrisches Lastprofil | Ein Datensatz für die Verteilung der elektrischen Last über einen Zeitraum. Hier können Zeitreihen für elektrische Lasten geladen werden. |
| Mittlerer Stromverbrauch eines Kunden pro Jahr | Gibt den mittleren Jahresstromverbraucht eines Kunden in MWh/Jahr an. Das elektrische Lastprofil wird auf diesen Wert skaliert. |
| Lastverschiebungskapazitäten Abwurf | Gibt an, wieviel Prozent der Last abgeworfen werden kann. |
| Lastverschiebungskapazitäten Steigerung | Gibt an, um wieviel Prozent die Last gesteigert werden kann. |
| Lastverschiebungsverzögerung | Gibt an, um wieviele Stunden eine Last verschoben werden kann. |
| Beschränkung Eigenverbrauch | Gibt eine Obergrenze für den Verbrauch von eigenerzeugten Strom an. |
| Optionale Beschränkung Eigenverbrauch | Gibt an, ob der Eigenverbrauch beschränkt werden soll. |

<center>
  <strong>Tabelle 3: Beschreibung der Einstellungen für elektrische Lasten</strong>
</center>

##### Energiesystematik

<!-- TODO: Hinzufügen -->

##### Hoheitssystematik

<!-- TODO: Hinzufügen -->

##### Endkundentarife

<!-- TODO: Hinzufügen -->

##### Geschäftsfeldtarife

<!-- TODO: Hinzufügen -->

### Systematik

<!-- TODO: Hinzufügen -->

### Märkte

In diesem Bereich werden Marktpreise und Marktrestriktionen der Optimierung festgelegt. Unter Optimierungshoheit wird definiert, welcher Unternehmensbereich die Optimierungshoheit über einzelne Märkte innehat. Unter Kurswerte wird der Wechselkurs zwischen CHF und EUR angegeben.

<!-- TODO: Tabelle übertragen -->

### Politik

Hier können die landesspezifischen Abgaben festlegt werden.

| Einstellung | Beschreibung |
|---|---|
| Kantonale CO2 Abgabe | Hier kann die Kantonale CO2 Abgabe als Zeitreihe festlegt werden. (gilt nur für die Schweiz) |
| Mehrwertsteuer | Legt die Mehrwertsteuer in Prozent fest. |
| Förderabgabe | Legt die Förderabgabe in Prozent fest. |

<center>
  <strong>Tabelle 4: Beschreibung der Einstellungen für Politik</strong>
</center>

### Umwelt

In diesem Bereich werden die für die Optimierung relevanten Klimadaten in Form von Zeitreihen für die Sonneneinstrahlung, die Außentemperatur und die Windgeschwindigkeit hinterlegt.

#### Globalstrahlung

| Einstellung | Beschreibung |
|---|---|
| Globalstrahlung | Hier kann die regionsbezogene Globalstrahlung als Zeitreihe festlegt werden. |

<center>
  <strong>Tabelle 5: Beschreibung der Einstellungen für Globalstrahlung</strong>
</center>

#### Außentemperatur

| Einstellung | Beschreibung |
|---|---|
| Außentemperatur | Hier kann die regionsbezogene Außentemperatur als Zeitreihe festlegt werden. |
| Messhöhe Außentemperatur | Legt die Höhe in Metern fest, in der die Außentemperatur gemessen wird. |

<center>
  <strong>Tabelle 6: Beschreibung der Einstellungen für Außentemperatur</strong>
</center>

#### Windgeschwindigkeit

| Einstellung | Beschreibung |
|---|---|
| Windgeschwindigkeit | Hier kann die regionsbezogene Windgeschwindigkeit als Zeitreihe festlegt werden. |
| Messhöhe Windgeschwindigkeit | Legt die Höhe in Metern fest, in der die Windgeschwindigkeit gemessen wird. |
| Rauhigkeitslänge | Legt die Rauigkeitslänge in Metern fest, in der die mittlere Windgeschwindigkeit theoretisch den Wert Null erreicht. |
<center>

  <strong>Tabelle 7: Beschreibung der Einstellungen für Windgeschwindigkeit</strong>
</center>
