<!-- TODO: Einleitung -->

<p align="center">
  <img src="img/example_case_overview.png" width="80%" />
  <br>
  <strong>Abbildung 1: Komponenten des Beispiel-Anwendungsfalls</strong>
</p>

<center>

| Komponenten   | Funktion                         | Beschreibung                                                                                                                      |
|---------------|----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| P1, P2, P3    | Verschiedene Prosumer            | Prosumer sind verschiedene Kundengruppen, die andere Elemente wie Lasten, Stromerzeuger und Energiesystematiken enthalten können. |
| L1, L2, L3    | Verschiedene Lasten              | Die einzelnen Lasten verbrauchen Strom.                                                                                           |
| LV1, LV2, LV3 | Verschiedene Photovoltaikanlagen | Photovoltaikanlagen erzeugen Strom aus Sonnenenergie.                                                                             |
| ES2, ES3      | Verschiedene Stromspeicher       | Stromspeicher können Energie zwischenspeichern und wieder abgeben.                                                                |
| EGrid         | Energienetz                      | In das Energienetz kann Strom eingespeist oder aus ihm entnommen werden.                                                          |
| EMarket       | Energiemarkt                     | Der Energiemarkt bestimmt den Strompreis. Falls nicht genug Strom erzeugt werden kann, muss hier Strom zugekauft werden.          |

<strong>Tabelle 1: Beschreibung der Komponenten des Beispiel-Anwendungsfalls</strong>
</center>

## Prognoseszenario erstellen

<p align="center">
  <img src="img/example_case_prognoseszenario_erstellen.png" width="80%" />
  <br>
  <strong>Abbildung 2: Prognoseszenario erstellen</strong>
</p>

Zur Erstellung eines Prognoseszenarios folgende Schritte ausführen:

1. Prognoseszenarien im Auswahlmenü auswählen
2. Im Eingabefeld Jahr "2021" als Jahr eingeben
3. Im Eingabefeld Name "Beispiel-Anwendungsfall" eingeben
5. Mittels des Hinzufügen-Buttons das Prognoseszenario zur Liste hinzufügen

Nun ist der in Abbildung 3 dargestellte Eintrag Liste hinzugefügt worden.

<p align="center">
  <img src="img/example_case_prognoseszenario_erstellen_finished_entry.png" />
  <br>
  <strong>Abbildung 3: Erstelltes Prognoseszenario</strong>
</p>

## Szenario zur Optimierung erstellen

Um alle Einstellungen am Szenario speichern zu können, muss über die Szenarioverwaltung ein Szenario erstellt werden.

<p align="center">
  <img src="img/example_case_szenario_erstellen.png" width="80%" />
  <br>
  <strong>Abbildung 4: Erstellung Szenario zur Optimierung</strong>
</p>

Zur Erstellung eines Szenarios in der Szenarioverwaltung folgende Schritte ausführen:

1. Szenarioverwaltung im Seitenmenü auswählen
2. Im Eingabefeld Szenarioname "Beispiel-Szenario" eingeben
3. Im Eingabefeld Ersteller einen Benutzernamen eingeben
4. Im Eingabefeld Beschreibung eine kurze Beschreibung des Szenarios eingeben
5. Mittels des Hinzufügen-Buttons das Szenario zur Liste hinzufügen

Nun ist der in Abbildung 5 dargestellte Eintrag am Ende der Liste hinzugefügt worden.

<p align="center">
  <img src="img/example_case_szenario_erstellen_finished_entry.png" />
  <br>
  <strong>Abbildung 4: Erstelltes Szenario zur Optimierung</strong>
</p>

## Auswahl initiales Jahr und Prognoseszenario

Für das Beispiel muss das Jahr 2021 gesetzt und das Prognoseszenario "Beispiel-Anwendungsfall" ausgewählt werden.

<p align="center">
  <img src="img/example_case_initial_year.png" width="80%" />
  <br>
  <strong>Abbildung 4: Auswahl initiales Jahr und Prognoseszenario</strong>
</p>

Für die Auswahl folgende Schritte ausführen:

1. Menüpunkt Initiales Jahr aus der Baumansicht auswählen
2. Die Option Stützjahr auswahlen und das Jahr 2021 eingeben
3. Bei der Option Vorauswahl Prognoseszenario, das Szenario "Beispiel-Anwendungsfall" ausgewählen

Die restlichen Einstellungen unverändert lassen.

## Auswahl Prosumer

Das Beispiel enthält drei verschiedene Kundengruppen. Diese müssen zuerst angelegt und danach mit einem eindeutigen Bezeichner versehen werden.

<p align="center">
  <img src="img/example_case_prosumer.png" width="80%" />
  <br>
  <strong>Abbildung 5: Erstellung von Kundengruppen</strong>
</p>

Für die Erstellung von Kundengruppen folgende Schritte ausführen:

1. Menüpunkt Prosumer aus der Baumansicht auswählen (Initiales Jahr -> Prosumer)
2. Mittels des <img src="img/tabs_plus_button.png" width="15px"> Symbols insgesamt drei Reiter erstellen
3. Für jeden Reiter den Bezeichner anpassen (P1, P2 und P3)

Die restlichen Einstellungen unverändert lassen.

## Auswahl Elektrische Lasten

Das Beispiel enthält drei verschiedene elektrische Lasten. Diese müssen zuerst angelegt und danach mit einem eindeutigen Bezeichner versehen werden. Es muss angegeben werden, dass sie im Modell verwendet werden. Außerdem muss für jede Last ein Zeitreihe für das Elektrische Lastprofil geladen werden.

<p align="center">
  <img src="img/example_case_lasten.png" width="80%" />
  <br>
  <strong>Abbildung 6: Erstellung von elektrischen Lasten</strong>
</p>

Für die Erstellung von elektrischen Lasten folgende Schritte ausführen:

1. Menüpunkt Elektrische Lasten aus der Baumansicht auswählen (Initiales Jahr -> Komponenten -> Verbrauchertechnologien -> Strom-Verbrauchertechnologie -> Elektrische Lasten)
2. Mittels des <img src="img/tabs_plus_button.png" width="15px"> Symbols insgesamt drei Reiter erstellen
3. Für jeden Reiter den Bezeichner anpassen (L1, L2 und L3)
4. Verwendung im Modell für alle drei Lasten auf Ja stellen
5. Für jede Last eine Zeitreihe für das Elektrische Lastprofil laden

Die restlichen Einstellungen unverändert lassen.

<!-- TODO: Zeitreihe laden zeigen -->

## Erstellung PV-Anlagen

Für das Beispiel müssen drei PV-Anlagen angelegt und danach mit einem eindeutigen Bezeichner versehen werden. Außerdem muss angegeben werden, dass sie im Modell verwendet werden.

<p align="center">
  <img src="img/example_case_pv.png" width="80%" />
  <br>
  <strong>Abbildung 6: Erstellung von PV-Anlagen</strong>
</p>

Für die Erstellung von PV-Anlagen folgende Schritte ausführen:

1. Menüpunkt PV-Anlagen aus der Baumansicht auswählen (Initiales Jahr -> Komponenten -> Kleinerzeugungstechnologien -> PV-Anlage)
2. Mittels des <img src="img/tabs_plus_button.png" width="15px"> Symbols insgesamt drei Reiter erstellen
3. Für jeden Reiter den Bezeichner anpassen (PV1, PV2 und PV3)
4. Verwendung im Modell für alle drei PV-Anlagen auf Ja stellen

## Erstellung Stromspeicher

Der Beispiel-Anwendungsfall enthält zwei Stromspeicher. Für diese müssen jweils ein Bezeichner ausgewählt und es muss angegeben werden, dass sie im Modell verwendet werden.

<p align="center">
  <img src="img/example_case_es.png" width="80%" />
  <br>
  <strong>Abbildung 7: Erstellung von Stromspeichern</strong>
</p>

Für die Erstellung der Stromspeicher folgende Schritte ausführen:

1. Menüpunkt Stromspeicher aus der Baumansicht auswählen (Initiales Jahr -> Komponenten -> Speichertechnologien -> Stromspeicher)
2. Mittels des <img src="img/tabs_plus_button.png" width="15px"> Symbols insgesamt drei Reiter erstellen
3. Für jeden Reiter den Bezeichner anpassen (ES2 und ES3)
4. Verwendung im Modell für alle Stromspeicher auf Ja stellen

## Auswahl Systematik

Im Menüpunkt Systematik kann bestimmt werden, wie die einzelnen Komponenten verbunden sind. Dazu können Zu- und Abflüsse von Strom von einzelnen Komponenten zu anderen Komponenten bestimmt werden.

### Zuflüsse

Zuflüsse bestimmen, von welchen anderen Komponenten Strom zur aktuell ausgewählten Komponente zufließt.

#### Strom-Verbrauchertechnologie

An dieser Stelle können die Stromspeicher und PV-Anlagen ausgewählt werden, die eine Energieverbindung mit der aktuell ausgewählten Strom-Verbrauchertechnologie haben sollen. Es kann ebenfalls ausgewählt werden, ob eine Energieverbindung vom Stromnetz vorhanden ist.

<p align="center">
  <img src="img/example_case_systematik_zufluss_verbraucher_L1.png" width="80%" />
  <br>
  <strong>Abbildung 8: Erstellung der Zuflüsse für Strom-Verbrauchertechnologien</strong>
</p>

Für die Erstellung der Zuflüsse folgende Schritte ausführen:

1. Menüpunkt Strom-Verbrauchertechnologie aus der Baumansicht auswählen (Initiales Jahr -> Systematik -> Zufluss -> Strom-Verbrauchertechnologie)
2. Einen Reiter auswahlen (z.B. L1)
3. Energieverbindung von Stromspeicher zu Prosumstorer entsprechend auf Ja setzen (L2 -> ES2, L3 -> ES3)
4. Energieverbindung von PV-Anlage zu Prosumstorer entsprechend auf Ja setzen (L1 -> PV1, L2 -> PV2, L3 -> PV3)
5. Energieverbindung von Stromnetz zu Prosumstorer auf ja setzen

In Abbildung 9 sind die fertigen Einstellungen für die Lasten L1, L2 und L3 zu sehen.

<p align="center">
  <img src="img/example_case_systematik_zufluss_verbraucher_all_finished.png" width="80%" />
  <br>
  <strong>Abbildung 9: Fertige Einstellungen der Zuflüsse für Strom-Verbrauchertechnologien</strong>
</p>

#### Stromspeicher

An dieser Stelle können die Stromspeicher und PV-Anlagen ausgewählt werden, die eine Energieverbindung mit dem aktuell ausgewählten Stromspeicher haben sollen. Es kann ebenfalls ausgewählt werden, ob eine Energieverbindung vom Stromnetz vorhanden ist.

<p align="center">
  <img src="img/example_case_systematik_zufluss_stromspeicher_ES2.png" width="80%" />
  <br>
  <strong>Abbildung 10: Erstellung der Zuflüsse für Stromspeicher</strong>
</p>

Für die Erstellung der Zuflüsse folgende Schritte ausführen:

1. Menüpunkt Stromspeicher aus der Baumansicht auswählen (Initiales Jahr -> Systematik -> Zufluss -> Stromspeicher)
2. Einen Reiter auswahlen (z.B. ES2)
3. Energieverbindung von PV-Anlage zu Prosumstorer entsprechend auf Ja setzen (ES2 -> PV2, ES3 -> PV3)
4. Energieverbindung von Stromnetz zu Prosumstorer auf ja setzen

In Abbildung 11 sind die fertigen Einstellungen für die Stromspeicher ES2 und ES3 zu sehen.

<p align="center">
  <img src="img/example_case_systematik_zufluss_stromspeicher_all_finished.png" width="80%" />
  <br>
  <strong>Abbildung 11: Fertige Einstellungen der Zuflüsse für Stromspeicher</strong>
</p>

#### Stromnetz

An dieser Stelle können die Stromspeicher und PV-Anlagen ausgewählt werden, die eine Energieverbindung mit dem Stromnetz haben sollen. Es kann ebenfalls ausgewählt werden, ob eine Energieverbindung vom Strommarkt bestehen soll.

<p align="center">
  <img src="img/example_case_systematik_zufluss_stromnetz.png" width="80%" />
  <br>
  <strong>Abbildung 12: Erstellung der Zuflüsse für Stromnetz</strong>
</p>

Für die Erstellung der Zuflüsse folgende Schritte ausführen:

1. Menüpunkt Stromnetz aus der Baumansicht auswählen (Initiales Jahr -> Systematik -> Zufluss -> Stromnetz)
2. Energieverbindung von Stromspeicher zu Prosumstorer für alle Stromspeicher auf Ja setzen (ES2, ES3)
4. Energieverbindung von PV-Anlage zu Prosumstorer für alle PV-Anlagen auf Ja setzen (PV1, PV2, PV3)
5. Energieverbindung von Strommarkt zu Prosumstorer auf ja setzen

### Abflüsse

Abflüsse bestimmen, zu welchen anderen Komponenten Strom von der aktuell ausgewählten Komponente abfließt.

#### Stromspeicher

Hier kann eingestellt werden, welche Stromspeicher Strom zu Strom-Verbrauchertechnologien oder dem Stromnetz abgeben.

<p align="center">
  <img src="img/example_case_systematik_abfluss_stromspeicher_ES2.png" width="80%" />
  <br>
  <strong>Abbildung 13: Erstellung der Abflüsse für Stromspeicher</strong>
</p>

Für die Erstellung der Abflüsse folgende Schritte ausführen:

1. Menüpunkt Stromspeicher aus der Baumansicht auswählen (Initiales Jahr -> Systematik -> Abfluss -> Stromspeicher)
2. Einen Reiter auswahlen (z.B. ES2)
3. Energieverbindung von Stromspeicher zu Prosumstorer (EGrid) auf Ja setzen
4. Energieverbindung von Stromspeicher zu Prosumstorer (L2, L3) auf Ja setzen (ES2 -> L2, ES3 -> L3)

In Abbildung 14 sind die fertigen Einstellungen für die Stromspeicher ES2 und ES3 zu sehen.

<p align="center">
  <img src="img/example_case_systematik_abfluss_stromspeicher_finished.png" width="80%" />
  <br>
  <strong>Abbildung 14: Fertige Einstellungen der Abflüsse für Stromspeicher</strong>
</p>

#### PV-Anlage

An dieser Stelle kann eingestellt werden, welche PV-Anlagen Strom zu Strom-Verbrauchertechnologien, Stromspeichern oder dem Stromnetz abgeben.

<p align="center">
  <img src="img/example_case_systematik_abfluss_pv_PV1.png" width="80%" />
  <br>
  <strong>Abbildung 15: Erstellung der Abflüsse für PV-Anlagen</strong>
</p>

Für die Erstellung der Abflüsse folgende Schritte ausführen:

1. Menüpunkt Stromspeicher aus der Baumansicht auswählen (Initiales Jahr -> Systematik -> Abfluss -> PV-Anlage)
2. Einen Reiter auswahlen (z.B. PV1)
3. Energieverbindung von Stromspeicher zu Prosumstorer (ES2, ES3) auf Ja setzen (PV2 -> ES2, PV3 -> ES3)
4. Energieverbindung von Stromspeicher zu Prosumstorer (L1, L2, L3) auf Ja setzen (PV1 -> L1, PV2 -> L2, PV3 -> L3)
5. Energieverbindung von Stromspeicher zu Prosumstorer (EGrid) auf Ja setzen

In Abbildung 16 sind die fertigen Einstellungen für die PV-Anlagen PV1, PV2 und PV3 zu sehen.

<p align="center">
  <img src="img/example_case_systematik_abfluss_pv_finished.png" width="80%" />
  <br>
  <strong>Abbildung 15: Fertige Einstellungen der Abflüsse für PV-Anlagen</strong>
</p>

#### Stromnetz

An dieser Stelle kann eingestellt werden, an welche Strom-Verbrauchertechnologien und Stromspeicher Strom aus dem abgeben werden kann.

<p align="center">
  <img src="img/example_case_systematik_abfluss_stromnetz.png width="80%" />
  <br>
  <strong>Abbildung 16: Erstellung der Abflüsse für das Stromnetz</strong>
</p>

Für die Erstellung der Abflüsse folgende Schritte ausführen:

1. Menüpunkt Stromnetz aus der Baumansicht auswählen (Initiales Jahr -> Systematik -> Abfluss -> Stromnetz)
2. Energieverbindung von Stromspeicher zu Prosumstorer (ES2, ES3) auf Ja setzen
4. Energieverbindung von Stromspeicher zu Prosumstorer (L1, L2, L3) auf Ja setzen
5. Energieverbindung von Stromspeicher zu Prosumstorer (EMarket) auf Ja setzen

#### Strommarkt

An dieser Stelle kann eingestellt werden, ob Strom vom Strommarkt an das Stromnetz abgegeben werden kann.

<p align="center">
  <img src="img/example_case_systematik_abfluss_strommarkt.png" width="80%" />
  <br>
  <strong>Abbildung 16: Erstellung Abflüsse für den Strommarkt</strong>
</p>

Für die Erstellung der Abflüsse folgende Schritte ausführen:

1. Menüpunkt Stromnetz aus der Baumansicht auswählen (Initiales Jahr -> Systematik -> Abfluss -> Strommarkt)
2. Energieverbindung von Stromspeicher zu Prosumstorer (EGrid) auf Ja setzen
