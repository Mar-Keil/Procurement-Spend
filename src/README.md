# Procurement-Spend

- [Transferleistung](tl/README.md) – Bedeutung der Procurement-Spend-Analyse für Einkauf, Produktion und Liquiditätsplanung bei Airbus Aerostructures
- [Bachelorarbeit](ba/README.md) – Datenaufbereitung, Prognose monatlicher Lieferantenzahlungen und Planungsnutzen bei Airbus Aerostructures

Mit den lokalen macOS-Skripten lässt sich jede Arbeit aus dem Projektstamm bauen und öffnen:

```sh
./run-latex-tl-mac.sh     # Transferleistung
./run-latex-ba-mac.sh  # Bachelorarbeit
```

Die Skripte sind in Git ignoriert. In einem frischen Checkout funktioniert der Build aus dem Projektstamm
mit `(cd src/tl && latexmk -pdf main.tex)` bzw. `(cd src/ba && latexmk -pdf main.tex)`.
Die erzeugten PDFs liegen unter `out/tl/main.pdf` und `out/ba/main.pdf`.
