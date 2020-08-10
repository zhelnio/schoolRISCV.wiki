
DRAWIO_SRC = diagram.drawio
DRAWIO_BIN = drawio

drawio_gui:
	$(DRAWIO_BIN) $(DRAWIO_SRC)

DRAWIO_OPT += --export
DRAWIO_OPT += --format svg
DRAWIO_OPT += --crop

drawio_cmd: $(DRAWIO_SRC)
	mkdir -p $(DIR_SVG)
	$(DRAWIO_BIN) $(DRAWIO_OPT) --output $(DIR_SVG)/diagram.svg --page-index 0 $<

