# Procurement-Spend

- [Transferleistung](TL/README.md) – Bedeutung der Procurement-Spend-Analyse für Einkauf, Produktion und Liquiditätsplanung bei Airbus Aerostructures
- [Bachelorarbeit](BA/README.md) – Datenaufbereitung, Prognose monatlicher Lieferantenzahlungen und Planungsnutzen bei Airbus Aerostructures

Aus dem Projektstamm lässt sich jede Arbeit einzeln bauen:

```sh
cd src/TL && latexmk -pdf main.tex
cd src/BA && latexmk -pdf main.tex
```

Die erzeugten PDFs liegen unter `out/TL/main.pdf` und `out/BA/main.pdf`.
