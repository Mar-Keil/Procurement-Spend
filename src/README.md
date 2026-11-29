# Procurement-Spend

- [Transferleistung](TL/README.md) – Bedeutung der Procurement-Spend-Analyse für Einkauf, Produktion und Liquiditätsplanung bei Airbus Aerostructures
- [Bachelorarbeit](BA/README.md) – Datenaufbereitung, Prognose monatlicher Lieferantenzahlungen und Planungsnutzen bei Airbus Aerostructures

Mit den lokalen macOS-Skripten lässt sich jede Arbeit aus dem Projektstamm bauen und öffnen:

```sh
./run-latex-tl-mac.sh     # Transferleistung
./run-latex-ba-mac.sh  # Bachelorarbeit
```

Die Skripte sind in Git ignoriert. In einem frischen Checkout funktioniert der Build aus dem Projektstamm
mit `latexmk -cd -pdf src/TL/main.tex` bzw. `latexmk -cd -pdf src/BA/main.tex`.
Die erzeugten PDFs liegen unter `out/TL/main.pdf` und `out/BA/main.pdf`.
