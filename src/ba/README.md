# Bachelorarbeit – Analyse und Prognose von Lieferantenzahlungen bei Airbus Aerostructures

**Geplanter Umfang** rund 40 Seiten

**Leitfrage**

Wie lassen sich Bestell- und Rechnungsdaten des Einkaufsbereichs von Airbus Aerostructures als Grundlage für
ein mathematisches Modell zur Prognose der monatlichen Lieferantenzahlungen aufbereiten und inwieweit kann die
daraus abgeleitete Prognose die Liquiditätsplanung unterstützen?

Die [Transferleistung](../tl/README.md) untersucht die Folgen ungeplant längerer Kapitalbindung für die
Liquidität und leitet daraus die Idee für eine Prognose der Lieferantenzahlungen ab. Die Bachelorarbeit
greift diesen betrieblichen Hintergrund in der Einleitung kurz auf. Ihr eigenständiger Beitrag besteht in
der Aufbereitung der Beschaffungsdaten, der Entwicklung und Prüfung der Prognose und der Bewertung ihres
Nutzens für die Liquiditätsplanung. Erste Daten wurden bereits zusammengetragen.

Über den Einsatz der [Auslieferungstabelle](../resources/tables/auslieferungen.tex) in der Einleitung wird
beim Schreiben entschieden. Bei einer Übernahme wird die Transferleistung als Vorarbeit genannt und die
Airbus-Originalquellen werden direkt an der Tabelle belegt.

## Aufbau

1. **Einleitung** (ca. 4 Seiten) – Kapitalbindung und verspätete Einzahlungen kurz als Anlass einordnen.
   Zielsetzung, Forschungsfrage und Aufbau erläutern.
2. **Datengrundlage und Aufbereitung der Lieferantenzahlungen** (ca. 10 Seiten) – Datenherkunft und Wahl der
   Bestelldaten als Ausgangspunkt begründen. Ableitung der Zahlungsreihe und Abweichungen zu tatsächlichen
   Auszahlungen nachvollziehbar machen.
3. **Grundlagen und Methodik der datenbasierten Prognose** (ca. 4 Seiten) – Modelle, Vergleichsverfahren
   und Aufbau der historischen Tests begründen.
4. **Anwendung der Prognose auf die Beschaffungsdaten** (ca. 7 Seiten) – Historische Zahlungsverläufe
   analysieren und die Prognose um offene Belege und geeignete zusätzliche Einflussgrößen erweitern.
5. **Technische Bewertung der Prognose** (ca. 6 Seiten) – Prognosegüte nach Modell und Vorlaufzeit sowie
   den Zusatznutzen von Belegdaten und Regressoren prüfen.
6. **Fachliche Bewertung und Grenzen für die Liquiditätsplanung** (ca. 6 Seiten) – Nutzung und Aussagekraft
   der Prognose anhand des Planungsbeispiels beurteilen.
7. **Fazit und Ausblick** (ca. 3 Seiten) – Leitfrage beantworten und mögliche Erweiterungen ableiten.

## Zielgröße und Zahlungslogik

Zielgröße ist die monatliche Summe der tatsächlichen Mittelabflüsse an Lieferanten in Euro. Jede Zahlung
wird dem Tag der Kontobelastung zugeordnet. Für Fremdwährungen gilt der Wechselkurs dieses Tages.

Für die Bachelorarbeit ist folgende Annahme zum Zahlungsablauf bei Airbus Aerostructures vorgesehen. Mit der
Zahlungsfreigabe beginnt die vereinbarte Zahlungsfrist. Aus Freigabedatum, Zahlungsbedingungen und den zwei
festen Zahlungstagen pro Monat ergibt sich der Zahlungstag. Es wird angenommen, dass die Zahlung zu diesem
Termin erfolgt. Rechnungsdatum und Freigabedatum bleiben getrennt erhalten. Für eine am Stichtag freigegebene,
offene Rechnung sind damit der Betrag in Rechnungswährung und der Zahlungsmonat bekannt. Bei einer
Fremdwährungsrechnung steht der spätere Umrechnungskurs zu diesem Zeitpunkt noch aus.

## Datenaufbereitung und historische Analyse

Die SAP-Rechnungsdaten und Einkaufsbestellungen bilden die Datengrundlage. Die Aufbereitung soll an einem
Beschaffungsvorgang nachvollziehbar machen, wie Bestellpositionen, Teilrechnungen, Freigaben und Zahlungen
zusammenhängen. Bei einer teilweise berechneten Bestellung zählt nur der noch unberechnete Teil zusätzlich
zu den Rechnungen. Für historische Auswertungen bleiben Originalbetrag, Währung und Umrechnungskurs erhalten.
So lässt sich bei einem Anstieg der Zahlungen nach Lieferant oder Materialgruppe untersuchen, welcher Anteil
auf Wechselkurse entfällt und welche Veränderungen anhand der Belege weiter erklärt werden können.

## Prognose und mögliche Regressoren

Für jeden historischen Prognosestichtag wird rekonstruiert, welcher Betrag für den Zielmonat bereits aus
offenen Verbindlichkeiten absehbar war. Als weitere Einflussgröße kommt der noch unberechnete Bestellwert
infrage, soweit Liefertermine und Zahlungsbedingungen damals bekannt waren. Für erwartete Zahlungen in
Fremdwährung ist die am Stichtag verwendete Wechselkursannahme zu dokumentieren. Der spätere Tageskurs
fließt erst in die Ermittlung des Ist-Betrags ein. Die konzernweite Auftrags- und Produktionsplanung liegt
außerhalb der verfügbaren Datenbasis.

Als zusätzlicher Regressor kommt die geplante Produktionsrate für das Folgejahr infrage, sofern für den
Einkaufsbereich relevante Planraten zum jeweiligen Prognosestichtag nachvollziehbar sind. Dabei ist zu
prüfen, mit welchem zeitlichen Versatz Materialbedarf und Lieferantenzahlungen zur geplanten Fertigung
stehen.

Ein möglicher Ansatz prognostiziert die Differenz zwischen Ist-Zahlungen und dem am Stichtag aus Belegen
absehbaren Betrag. Eine Alternative prognostiziert die gesamte Monatssumme und verwendet den absehbaren
Betrag als Regressor. Als Vergleichsverfahren kommen die saisonal-naive Vorjahresregel, exponentielle
Glättung (AutoETS) und Prophet infrage. Welche Varianten sich prüfen lassen, hängt davon ab, wie vollständig
frühere Belegstände rekonstruierbar sind. Sind nur historische Zahlungssummen verlässlich verfügbar, lässt
sich der Vergleich auf diese Zeitreihen stützen.

## Bewertung des Planungsnutzens

Historische Prognosen werden mit dem damaligen Informationsstand nachgestellt und mit den tatsächlichen
Auszahlungen verglichen. Der absolute Fehler in Euro zeigt die Größenordnung der Abweichungen je Vorlauf.
Für die Liquiditätsplanung zählt zusätzlich, wie oft und um welchen Betrag der Mittelbedarf unterschätzt
wird. Ein Vergleich mit und ohne den jeweiligen Regressor zeigt, welchen Beitrag er zur Prognose leistet.

Als Planungsbeispiel dient die Frage, wie gut sich im Januar die Lieferantenzahlungen für September abschätzen
lassen. Bei acht Monaten Vorlauf interessiert den Fachbereich, ob sich ein Monat mit geringer Belastung
rechtzeitig erkennen lässt und welche Beträge bereits durch Belege gestützt sind.

## Literatur für den Einstieg

- Hyndman und Athanasopoulos, *Forecasting: Principles and Practice*, Abschnitt 5.2, zur saisonal-naiven
  Referenzmethode. Saad et al. (2023), Abb. 6, vergleichen Prophet, AutoETS und die Vorjahresregel auf
  monatlichen Zeitreihen. Die Rangfolge hängt unter anderem vom Fehlermaß ab.
  [Lehrbuch](https://otexts.com/fpp3/toolbox.html#seasonal-na%C3%AFve-method) ·
  [Vergleichsstudie](https://proceedings.mlr.press/v202/saad23a/saad23a.pdf#page=7)

Die LaTeX-Builddateien liegen im Ordner `out/ba` im Projektstamm.
