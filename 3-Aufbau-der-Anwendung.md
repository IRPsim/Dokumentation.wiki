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

<!-- TODO: Besseren Screenshot mit Eingaben und Ergebnisse Reiter machen -->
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
| <img src="img/timeseries_display_2D_aggregation_icon.png"> | Aggregation | Mit dem Aggregations-Button können verschiedene Aggregierungen ausgewählt werden. Dadurch wird das Diagramm angepasst. Dazu wird nach klicken des Icons ein Dropdown-Menü eingeblendet. <br><center><img src="img/timeseries_display_aggregation.png"><br><strong> Abbildung 9.1: Aggregation</strong></center><br> Über das Dropdown-Menü können die folgenden Aggregationen ausgewählt werden: <ul><li>keine Aggregation</li><li>Summe</li><li>Durchschnitt</li><li>Perzentil 10% ¦ 50% ¦ 90%</li><li>Perzentil 25% ¦ 50% ¦ 75%</li><li>Perzentil 20% ¦ 70% ¦ 90%</li></ul> |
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

## Märkte

In diesem Bereich werden Marktpreise und Marktrestriktionen der Optimierung festgelegt. Unter Optimierungshoheit wird definiert, welcher Unternehmensbereich die Optimierungshoheit über einzelne Märkte innehat. Unter Kurswerte wird der Wechselkurs zwischen CHF und EUR angegeben.

### Optimierungshoheit

Hier wird die Optimierungshoheit für die einzelnen Märkte bestimmt. Die Märkte können jeweils über einen Reiter ausgewählt werden.

| Einstellung | Beschreibung |
|---|---|
| Verwendung im Modell | Legt fest, ob der ausgewählte Markt im Modell berücksichtigt werden soll. |
| Optimierungshoheit Energiemärkte | Legt den Akteur fest, der die Optimierungshoheit über die Energiemärkte besitzen soll. Zur Auswahl stehen DES, NS, SMS, SS und TS. |

<center>
  <strong>Tabelle 4: Beschreibung der Einstellungen für den Optimierungshoheit</strong>
</center>

### Strommarkt

| Einstellung | Beschreibung |
|---|---|
| Marktpreis Strom | Legt den Marktpreis für Strom als Preiszeitreihe fest. |
| Marktleistungspreis Strom | Legt den Marktleistungspreis für Strom in EUR/MW fest. |
| Arbeitspreis SwissGrid | Legt den SwissGrid Arbeitspreis für Strom als Preiszeitreihe fest. |
| Marktleistungsmessung Strom Leistungsuntergrenze | Gibt eine Leistungsgrenze in MW für die Leistungsmessung an. |
| Marktpreis Strom in CHF | Legt fest, ob die Marktpreise für Strom in CHF angegeben werden. |
| Marktpreis Strom in EUR | Legt fest, ob die Marktpreise für Strom in EUR angegeben wird. |

<center>
  <strong>Tabelle 5: Beschreibung der Einstellungen für den Strommarkt</strong>
</center>

### Gasmarkt

| Einstellung | Beschreibung |
|---|---|
| Marktpreis Erdgas | Legt den Marktpreis für Erdgas als Preiszeitreihe fest. |
| Marktpreis Erdgas in CHF | Legt fest, ob die Marktpreise für Erdgas in CHF angegeben werden. |
| Marktpreis Erdgas in EUR | Legt fest, ob die Marktpreise für Erdgas in EUR angegeben werwerdenden. |

<center>
  <strong>Tabelle 6: Beschreibung der Einstellungen für den Gasmarkt</strong>
</center>

### Wärmemarkt

| Einstellung | Beschreibung |
|---|---|
| Einkaufspreis Wärme | Legt den Einkaufspreis für Wärme als Preiszeitreihe fest. |
| Verkaufspreis Wärme | Legt den Verkaufspreis für Wärme als Preiszeitreihe fest. |
| Marktpreis Wärme in CHF | Legt fest, ob die Marktpreise für Wärme in CHF angegeben werden. |
| Marktpreis Wärme in EUR | Legt fest, ob die Marktpreise für Wärme in EUR angegeben werden. |

<center>
  <strong>Tabelle 7: Beschreibung der Einstellungen für den Wärmemarkt</strong>
</center>

### Reservemärkte

#### Primär

| Einstellung | Beschreibung |
|---|---|
| Entgelt negative Primärleistung | Legt das Entgelt für negative Primärleistung als Preiszeitreihe fest. |
| Entgelt positive Primärregelleistung | Legt das Entgelt für positive Primärleistung als Preiszeitreihe fest. |
| Blockgebotslänge positive Primärregelleistung | Legt die Länge des Blockgebots für positive Primärregelleistung in Stunden (h) fest. |
| Blockgebotslänge negative Primärregelleistung | Legt die Länge des Blockgebots für negative Primärregelleistung in Stunden (h) fest. |
| Mindesgebot positive Primärregelleistung | Legt einen Mindestwert in MW für ein Gebot am positiven Primärregelleitungsmarkt fest. |
| Symmetriegebot positive und negative Primärregelleistung | Legt fest, ob für positive und negative Primärregelleistung das Symmetriegebot gilt |
| Mindesgebot negative Primärregelleistung | Legt einen Mindestwert in MW für ein Gebot am negative Primärregelleitungsmarkt fest. |
| Bedarf Vorhaltung positive Primärregelleistung | Legt den Bedarf an vorgehaltener positiver Primärregelleistung als Zeitreihe fest. |
| Bedarf Vorhaltung negative Primärregelleistung | Legt den Bedarf an vorgehaltener negative Primärregelleistung als Zeitreihe fest. |
| Entgelte für Primärregelenergie in CHF | Legt fest, ob die Entgelte für Primärregelenergie in CHF angegeben werden. |
| Entgelte für Primärregelenergie in EUR | Legt fest, ob die Entgelte für Primärregelenergie in EUR angegeben werden. |

<center>
  <strong>Tabelle 8: Beschreibung der Einstellungen den primären Reservemarkt</strong>
</center>

#### Sekundär

| Einstellung | Beschreibung |
|---|---|
| Entgelt negative Sekundärleistung | Legt das Entgelt für negative Sekundärleistung als Preiszeitreihe fest. |
| Entgelt positive Sekundärregelleistung | Legt das Entgelt für positive Sekundärleistung als Preiszeitreihe fest. |
| Blockgebotslänge positive Sekundärregelleistung | Legt die Länge des Blockgebots für positive Sekundärregelleistung in Stunden (h) fest. |
| Blockgebotslänge negative Sekundärregelleistung | Legt die Länge des Blockgebots für negative Sekundärregelleistung in Stunden (h) fest. |
| Mindesgebot positive Sekundärregelleistung | Legt einen Mindestwert in MW für ein Gebot am positiven Sekundärregelleitungsmarkt fest. |
| Symmetriegebot positive und negative Sekundärregelleistung | Legt fest, ob für positive und negative Sekundärregelleistung das Symmetriegebot gilt |
| Mindesgebot negative Sekundärregelleistung | Legt einen Mindestwert in MW für ein Gebot am negative Sekundärregelleitungsmarkt fest. |
| Bedarf Vorhaltung positive Sekundärregelleistung | Legt den Bedarf an vorgehaltener positiver Sekundärregelleistung als Zeitreihe fest. |
| Bedarf Vorhaltung negative Sekundärregelleistung | Legt den Bedarf an vorgehaltener negative Sekundärregelleistung als Zeitreihe fest. |
| Entgelte für Sekundärregelenergie in CHF | Legt fest, ob die Entgelte für Sekundärregelenergie in CHF angegeben werden. |
| Entgelte für Sekundärregelenergie in EUR | Legt fest, ob die Entgelte für Sekundärregelenergie in EUR angegeben werden. |

<center>
  <strong>Tabelle 9: Beschreibung der Einstellungen den sekundären Reservemarkt</strong>
</center>

#### Tertiär

| Einstellung | Beschreibung |
|---|---|
| Entgelt negative Tertiärleistung | Legt das Entgelt für negative Tertiärleistung als Preiszeitreihe fest. |
| Entgelt positive Tertiärregelleistung | Legt das Entgelt für positive Tertiärleistung als Preiszeitreihe fest. |
| Blockgebotslänge positive Tertiärregelleistung | Legt die Länge des Blockgebots für positive Tertiärregelleistung in Stunden (h) fest. |
| Blockgebotslänge negative Tertiärregelleistung | Legt die Länge des Blockgebots für negative Tertiärregelleistung in Stunden (h) fest. |
| Mindesgebot positive Tertiärregelleistung | Legt einen Mindestwert in MW für ein Gebot am positiven Tertiärregelleitungsmarkt fest. |
| Symmetriegebot positive und negative Tertiärregelleistung | Legt fest, ob für positive und negative Tertiärregelleistung das Symmetriegebot gilt |
| Mindesgebot negative Tertiärregelleistung | Legt einen Mindestwert in MW für ein Gebot am negative Tertiärregelleitungsmarkt fest. |
| Bedarf Vorhaltung positive Tertiärregelleistung | Legt den Bedarf an vorgehaltener positiver Tertiärregelleistung als Zeitreihe fest. |
| Bedarf Vorhaltung negative Tertiärregelleistung | Legt den Bedarf an vorgehaltener negative Tertiärregelleistung als Zeitreihe fest. |
| Entgelte für Tertiärregelenergie in CHF | Legt fest, ob die Entgelte für Tertiärregelenergie in CHF angegeben werden. |
| Entgelte für Tertiärregelenergie in EUR | Legt fest, ob die Entgelte für Tertiärregelenergie in EUR angegeben werden. |

<center>
  <strong>Tabelle 10: Beschreibung der Einstellungen den tertiären Reservemarkt</strong>
</center>

### Flexibilitätsmarkt

| Einstellung | Beschreibung |
|---|---|
| Entgelt negative Flexibilitätsleistung | Legt das Entgelt für negative Flexibilitätsleistung in Form einer Preiszeitreihe fest. |
| Entgelt positive Flexibilitätsleistung | Legt das Entgelt für positive Flexibilitätsleistung in Form einer Preiszeitreihe fest. |
| Mindesgebot positiver Flexibilitätsmarkt | Legt einen Mindestwert für ein Gebot am positiven Flexibilitätsmarkt in Form einer Zeitreihe fest. |
| Mindesgebot negativer Flexibilitätsmarkt | Legt einen Mindestwert für ein Gebot am negativen Flexibilitätsmarkt in Form einer Zeitreihe fest. |
| Maximalgebot positiver Flexibilitätsmarkt | Legt einen Maximalwert für ein Gebot am positiver Flexibilitätsmarkt in Form einer Zeitreihe fest. |
| Maximalgebot negativer Flexibilitätsmarkt | Legt einen Maximalwert für ein Gebot am negativen Flexibilitätsmarkt in Form einer Zeitreihe fest. |
| Blockgebotslänge positive Flexibilitätsleistung | Gibt die Länge des Blockgebots für positive Flexibilitätsleistung in Stunden (h) an. |
| Blockgebotslänge negative Flexibilitätsleistung | Gibt die Länge des Blockgebots für negative Flexibilitätsleistung in Stunden (h) an. |
| Engelte für Flexibilitätregelenergie in CHF | Legt fest, ob die Entgelte für Flexibilitätregelenergie in CHF angegeben werden. |
| Entgelte für Flexibilitätregelenergie in EUR | Legt fest, ob die Entgelte für Flexibilitätregelenergie in EUR angegeben werden. |

<center>
  <strong></strong>Tabelle 11: Beschreibung der Einstellungen den Flexibilitätsmarkt</strong>
</center>

### Sonstige

#### Ölmarkt

| Einstellung | Beschreibung |
|---|---|
| Marktpreis Öl | Legt den Marktpreis für Öl als Preiszeitreihe fest. |
| Marktpreis in CHF | Legt fest, ob der Marktpreis für Öl in CHF angegeben wird. |
| Marktpreis in EUR | Legt fest, ob der Marktpreis für Öl in EUR angegeben wird. |

<center>
  <strong></strong>Tabelle 12: Beschreibung der Einstellungen den Ölmarkt</strong>
</center>

#### Abfallmarkt


| Einstellung | Beschreibung |
|---|---|
| Marktgutschrift Abfall | Legt die Marktgutschrift für Abfall als Preiszeitreihe fest. |
| Marktpreis in CHF | Legt fest, ob der Marktpreis für Abfall in CHF angegeben wird. |
| Marktpreis in EUR | Legt fest, ob der Marktpreis für Abfall in EUR angegeben wird. |

<center>
  <strong></strong>Tabelle 13: Beschreibung der Einstellungen den Abfallmarkt</strong>
</center>

#### Biomassemarkt

| Einstellung | Beschreibung |
|---|---|
| Marktpreis Biomasse (fest) | Legt den Marktpreis für feste Biomasse als Preiszeitreihe fest. |
| Marktpreis Biomasse (flüssig) | Legt den Marktpreis für flüssige Biomasse als Preiszeitreihe fest. |
| Marktpreis Biomasse (gasförmig) | Legt den Marktpreis für gasförmige Biomasse als Preiszeitreihe fest. |
| Marktpreis in CHF | Legt fest, ob der Marktpreis für Biomasse in CHF angegeben wird. |
| Marktpreis in EUR | Legt fest, ob der Marktpreis für Biomasse in EUR angegeben wird. |

<center>
  <strong></strong>Tabelle 14: Beschreibung der Einstellungen den Biomassemarkt</strong>
</center>

#### Braunkohlemarkt

| Einstellung | Beschreibung |
|---|---|
| Marktpreis Braunkohle | Legt die Marktpreis für Braunkohle als Preiszeitreihe fest. |
| Marktpreis in CHF | Legt fest, ob der Marktpreis für Braunkohle in CHF angegeben wird. |
| Marktpreis in EUR | Legt fest, ob der Marktpreis für Braunkohle in EUR angegeben wird. |

<center>
  <strong></strong>Tabelle 15: Beschreibung der Einstellungen den Braunkohlemarkt</strong>
</center>

#### Steinkohlemarkt

| Einstellung | Beschreibung |
|---|---|
| Marktpreis Steinkohle | Legt die Marktpreis für Steinkohle als Preiszeitreihe fest. |
| Marktpreis in CHF | Legt fest, ob der Marktpreis für Steinkohle in CHF angegeben wird. |
| Marktpreis in EUR | Legt fest, ob der Marktpreis für Steinkohle in EUR angegeben wird. |

<center>
  <strong></strong>Tabelle 16: Beschreibung der Einstellungen den Steinkohlemarkt</strong>
</center>

#### Kältemarkt

| Einstellung | Beschreibung |
|---|---|
| Marktpreis Kälte | Legt die Marktpreis für Kälte als Preiszeitreihe fest. |
| Marktpreis in CHF | Legt fest, ob der Marktpreis für Kälte in CHF angegeben wird. |
| Marktpreis in EUR | Legt fest, ob der Marktpreis für Kälte in EUR angegeben wird. |

<center>
  <strong></strong>Tabelle 17: Beschreibung der Einstellungen den Kältemarkt</strong>
</center>

#### Wasserstoffmarkt

| Einstellung | Beschreibung |
|---|---|
| Marktpreis Wasserstoff | Legt die Marktpreis für Wasserstoff als Preiszeitreihe fest. |
| Marktpreis in CHF | Legt fest, ob der Marktpreis für Wasserstoff in CHF angegeben wird. |
| Marktpreis in EUR | Legt fest, ob der Marktpreis für Wasserstoff in EUR angegeben wird. |

<center>
  <strong></strong>Tabelle 18: Beschreibung der Einstellungen den Wasserstoffmarkt</strong>
</center>

#### Chemischer-Stoffmarkt

| Einstellung | Beschreibung |
|---|---|
| Marktpreis Chemischer-Stoff | Legt die Marktpreis für den chemischen Stoff als Preiszeitreihe fest. |
| Marktpreis in CHF | Legt fest, ob der Marktpreis für den chemischen Stoff in CHF angegeben wird. |
| Marktpreis in EUR | Legt fest, ob der Marktpreis für den chemischen Stoff in EUR angegeben wird. |

<center>
  <strong></strong>Tabelle 19: Beschreibung der Einstellungen den Chemischer-Stoffmarkt</strong>
</center>

### Zertifikatemarkt

| Einstellung | Beschreibung |
|---|---|
| Marktpreis CO2 | Gibt den Marktpreis für CO2-Zertifikate in Form einer Preiszeitreihe an. |
| Marktpreis CO2 in CHF | Legt fest, ob der Marktpreis für CO2-Zertifikate in CHF angegeben wird. |
| Marktpreis CO2 in EUR | Legt fest, ob der Marktpreis für CO2-Zertifikate in EUR angegeben wird. |
| Grün-Zertifikatepreis | Gibt den Marktpreis für Grün-Zertifikate in Form einer Preiszeitreihe an. |
| Marktpreis CO2 in CHF | Legt fest, ob der Marktpreis für Grün-Zertifikate in CHF angegeben wird. |
| Marktpreis CO2 in EUR | Legt fest, ob der Marktpreis für Grün-Zertifikate in EUR angegeben wird. |

<center>
  <strong></strong>Tabelle 20: Beschreibung der Einstellungen den Zertifikatemarkt</strong>
</center>

### Kurswerte

| Einstellung | Beschreibung |
|---|---|
| Kalkulationszins | Legt den Kalkulationszins des Unternehmens in Prozent fest. |
| Wechselkurs EUR in CHF | Legt den Wechselkurs von EUR in CHF fest. |
| CO2 Emissionsfaktor Strom | Gibt den CO2-Emissionsfaktor für den Strommix in CO2/MWh  an. |

<center>
  <strong></strong>Tabelle 21: Beschreibung der Einstellungen den Kurswerte</strong>
</center>

## Politik

Hier können die landesspezifischen Abgaben festlegt werden.

| Einstellung | Beschreibung |
|---|---|
| Kantonale CO2 Abgabe | Hier kann die Kantonale CO2 Abgabe als Zeitreihe festlegt werden. (gilt nur für die Schweiz) |
| Mehrwertsteuer | Legt die Mehrwertsteuer in Prozent fest. |
| Förderabgabe | Legt die Förderabgabe in Prozent fest. |

<center>
  <strong>Tabelle 22: Beschreibung der Einstellungen für Politik</strong>
</center>

## Umwelt

In diesem Bereich werden die für die Optimierung relevanten Klimadaten in Form von Zeitreihen für die Sonneneinstrahlung, die Außentemperatur und die Windgeschwindigkeit hinterlegt.

### Globalstrahlung

| Einstellung | Beschreibung |
|---|---|
| Globalstrahlung | Hier kann die regionsbezogene Globalstrahlung als Zeitreihe festlegt werden. |

<center>
  <strong>Tabelle 23: Beschreibung der Einstellungen für Globalstrahlung</strong>
</center>

### Außentemperatur

| Einstellung | Beschreibung |
|---|---|
| Außentemperatur | Hier kann die regionsbezogene Außentemperatur als Zeitreihe festlegt werden. |
| Messhöhe Außentemperatur | Legt die Höhe in Metern fest, in der die Außentemperatur gemessen wird. |

<center>
  <strong>Tabelle 24: Beschreibung der Einstellungen für Außentemperatur</strong>
</center>

### Windgeschwindigkeit

| Einstellung | Beschreibung |
|---|---|
| Windgeschwindigkeit | Hier kann die regionsbezogene Windgeschwindigkeit als Zeitreihe festlegt werden. |
| Messhöhe Windgeschwindigkeit | Legt die Höhe in Metern fest, in der die Windgeschwindigkeit gemessen wird. |
| Rauhigkeitslänge | Legt die Rauigkeitslänge in Metern fest, in der die mittlere Windgeschwindigkeit theoretisch den Wert Null erreicht. |
<center>

  <strong>Tabelle 25: Beschreibung der Einstellungen für Windgeschwindigkeit</strong>
</center>
