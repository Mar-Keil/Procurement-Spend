# Procurement-Spend

- [Transferleistung](tl/README.md) – Folgen ungeplant längerer Kapitalbindung für die Liquidität von Airbus
- [Bachelorarbeit](ba/README.md) – Aufbereitung von Beschaffungsdaten sowie Entwicklung und Bewertung einer Prognose monatlicher Lieferantenzahlungen

Mit den lokalen macOS-Skripten lässt sich jede Arbeit aus dem Projektstamm bauen und öffnen:

```sh
./run-latex-tl.sh     # Transferleistung
./run-latex-ba.sh  # Bachelorarbeit
./run-latex-auftragsklaerung.sh  # Auftragsklärung
```

Die Skripte sind in Git ignoriert. In einem frischen Checkout funktioniert der Build aus dem Projektstamm
mit `(cd src/tl && latexmk -pdf main.tex)` bzw. `(cd src/ba && latexmk -pdf main.tex)`.
Die erzeugten PDFs liegen unter `out/tl/main.pdf` und `out/ba/main.pdf`.
Die Auftragsklärung lässt sich mit `(cd src/auftragsklaerung && latexmk -pdf main.tex)` bauen.
Ihre PDF liegt unter `out/auftragsklaerung/main.pdf`.
