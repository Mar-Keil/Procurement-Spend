# Bachelorarbeit – Analyse und Prognose von Lieferantenzahlungen bei Airbus Aerostructures

**Geplanter Umfang** rund 40 Seiten

**Arbeitsfrage**  
Wie lassen sich die verfügbaren Beschaffungsdaten für eine Prognose der monatlichen Lieferantenzahlungen
aufbereiten, welche Einflussgrößen verbessern die Prognose und welchen Nutzen hat sie für die
Liquiditätsplanung bei Airbus Aerostructures?

Die [Transferleistung](../TL/README.md) begründet die betriebliche Relevanz der Analyse. Die Bachelorarbeit
untersucht diese Fragen empirisch für den betrachteten Einkaufsbereich. Erste Daten wurden bereits
zusammengetragen.

## Zielgröße und Zahlungslogik

Zielgröße ist die monatliche Summe der tatsächlichen Mittelabflüsse an Lieferanten in Euro. Jede Zahlung
wird dem Tag der Kontobelastung zugeordnet. Für Fremdwährungen gilt der Wechselkurs dieses Tages.

Für beide Arbeiten gilt folgende Annahme zum Zahlungsablauf bei Airbus Aerostructures. Mit der Zahlungsfreigabe
beginnt die vereinbarte Zahlungsfrist. Aus Freigabedatum, Zahlungsbedingungen und den zwei festen Zahlungstagen
pro Monat ergibt sich der Zahlungstag. Es wird angenommen, dass die Zahlung zu diesem Termin erfolgt.
Rechnungsdatum und Freigabedatum bleiben getrennt erhalten. Damit sind für eine am Stichtag freigegebene,
offene Rechnung der Betrag in Rechnungswährung und der Zahlungsmonat bekannt. Bei einer Fremdwährungsrechnung
steht der spätere Umrechnungskurs zu diesem Zeitpunkt noch aus.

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

Die LaTeX-Builddateien liegen im Ordner `out/BA` im Projektstamm.
