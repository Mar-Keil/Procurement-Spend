TEXBIN ?= /Library/TeX/texbin
MAIN ?= main
BUILD_DIR ?= ../../out/tl

.PHONY: all pdf clean distclean

all: pdf

pdf:
	mkdir -p $(BUILD_DIR)
	$(TEXBIN)/pdflatex -interaction=nonstopmode -halt-on-error -output-directory=$(BUILD_DIR) $(MAIN).tex
	cd $(BUILD_DIR) && BIBINPUTS=.:$(CURDIR):$(CURDIR)/../resources: $(TEXBIN)/bibtex $(MAIN)
	$(TEXBIN)/pdflatex -interaction=nonstopmode -halt-on-error -output-directory=$(BUILD_DIR) $(MAIN).tex
	$(TEXBIN)/pdflatex -interaction=nonstopmode -halt-on-error -output-directory=$(BUILD_DIR) $(MAIN).tex

clean:
	rm -f $(BUILD_DIR)/*.aux $(BUILD_DIR)/*.bbl $(BUILD_DIR)/*.bcf $(BUILD_DIR)/*.blg \
	      $(BUILD_DIR)/*.fdb_latexmk $(BUILD_DIR)/*.fls $(BUILD_DIR)/*.lof $(BUILD_DIR)/*.log \
	      $(BUILD_DIR)/*.out $(BUILD_DIR)/*.run.xml $(BUILD_DIR)/*.toc

distclean: clean
	rm -f $(BUILD_DIR)/$(MAIN).pdf
