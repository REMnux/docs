---
description: Tools on REMnux for examining PDF files, including pdf-parser.py, pdfid.py, peepdf-3, and qpdf, with notes on what each one does.
---

# PDF

## pdftk-java

Edit, create, and examine PDF files.

**Website**: [https://gitlab.com/pdftk-java/pdftk](https://gitlab.com/pdftk-java/pdftk)\
**Author**: Marc Vinyals\
**License**: GNU General Public License (GPL) v2: [https://gitlab.com/pdftk-java/pdftk/-/blob/master/LICENSE](https://gitlab.com/pdftk-java/pdftk/-/blob/master/LICENSE)\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**Notes**: pdftk\
**State File**: [remnux.packages.pdftk-java](https://github.com/REMnux/salt-states/blob/master/remnux/packages/pdftk-java.sls)

## pdfresurrect

Extract previous versions of content from PDF files.

**Website**: [https://github.com/enferex/pdfresurrect](https://github.com/enferex/pdfresurrect)\
**Author**: Matt Davis\
**License**: GNU General Public License (GPL) v3: [https://github.com/enferex/pdfresurrect/blob/master/LICENSE](https://github.com/enferex/pdfresurrect/blob/master/LICENSE)\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**State File**: [remnux.packages.pdfresurrect](https://github.com/REMnux/salt-states/blob/master/remnux/packages/pdfresurrect.sls)

## qpdf

Manipulate (merge, convert, transform) PDF files.

**Website**: [http://qpdf.sourceforge.net/](http://qpdf.sourceforge.net/)\
**Author**: Jay Berkenbilt\
**License**: Apache License 2.0: [https://github.com/qpdf/qpdf/blob/master/LICENSE.txt](https://github.com/qpdf/qpdf/blob/master/LICENSE.txt)\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**State File**: [remnux.packages.qpdf](https://github.com/REMnux/salt-states/blob/master/remnux/packages/qpdf.sls)

## peepdf-3

Examine elements of the PDF file.

**Website**: [https://github.com/digitalsleuth/peepdf-3](https://github.com/digitalsleuth/peepdf-3)\
**Author**: Jose Miguel Esparza and Corey Forman\
**License**: GNU General Public License (GPL) v3: [https://github.com/digitalsleuth/peepdf-3/blob/main/COPYING](https://github.com/digitalsleuth/peepdf-3/blob/main/COPYING)\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**Limitations on arm64**: JavaScript emulation is unavailable.\
**Notes**: To run the tool, use the command "peepdf".\
**State File**: [remnux.python3-packages.peepdf-3](https://github.com/REMnux/salt-states/blob/master/remnux/python3-packages/peepdf-3.sls)

## pdftool.py

Analyze PDF files to identify incremental updates to the document.

**Website**: [https://blog.didierstevens.com/2021/01/31/new-tool-pdftool-py/](https://blog.didierstevens.com/2021/01/31/new-tool-pdftool-py/)\
**Author**: Didier Stevens: [https://x.com/DidierStevens](https://x.com/DidierStevens)\
**License**: Public Domain\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**State File**: [remnux.scripts.didier-stevens-scripts](https://github.com/REMnux/salt-states/blob/master/remnux/scripts/didier-stevens-scripts.sls)

## pdfid.py

Identify suspicious elements of the PDF file.

**Website**: [https://blog.didierstevens.com/programs/pdf-tools/](https://blog.didierstevens.com/programs/pdf-tools/)\
**Author**: Didier Stevens: [https://x.com/DidierStevens](https://x.com/DidierStevens)\
**License**: Public Domain\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**State File**: [remnux.scripts.didier-stevens-scripts](https://github.com/REMnux/salt-states/blob/master/remnux/scripts/didier-stevens-scripts.sls)

## pdf-parser.py

Examine elements of the PDF file.

**Website**: [https://blog.didierstevens.com/programs/pdf-tools/](https://blog.didierstevens.com/programs/pdf-tools/)\
**Author**: Didier Stevens: [https://x.com/DidierStevens](https://x.com/DidierStevens)\
**License**: Public Domain\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**State File**: [remnux.scripts.didier-stevens-scripts](https://github.com/REMnux/salt-states/blob/master/remnux/scripts/didier-stevens-scripts.sls)

## Origamindee

Parse, modify, generate PDF files.

**Website**: [https://github.com/mindee/origamindee](https://github.com/mindee/origamindee)\
**Author**: Guillaume Delugre (original), Mindee (fork maintainer)\
**License**: GNU Lesser General Public License (LGPL) v3\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**Notes**: pdfcop, pdfdecompress, pdfdecrypt, pdfextract, etc.\
**State File**: [remnux.rubygems.origamindee](https://github.com/REMnux/salt-states/blob/master/remnux/rubygems/origamindee.sls)

## mutool

Examine, convert, and manipulate PDF files, including extracting embedded streams and repairing malformed documents.

**Website**: [https://mupdf.com](https://mupdf.com)\
**Author**: Artifex Software: [https://artifex.com](https://artifex.com)\
**License**: GNU Affero General Public License (AGPL) v3: [https://www.gnu.org/licenses/agpl-3.0.html](https://www.gnu.org/licenses/agpl-3.0.html)\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**Notes**: Installed from the Ubuntu mupdf-tools package.\
**State File**: [remnux.packages.mutool](https://github.com/REMnux/salt-states/blob/master/remnux/packages/mutool.sls)
