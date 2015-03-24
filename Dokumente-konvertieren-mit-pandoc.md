[Pandoc](http://johnmacfarlane.net/pandoc/) ist ein geniales Tool, um alle möglichen Arten von Dokumenten in andere zu übersetzen. So kann es aus HTML/Tex/docx/markdown wiederum Dateien in HTML/Tex/docx/markdown/rtf/pdf erstellen. In Verbindung mit Markdown ist es also ein tolles Tool, um Dokumente zu erstellen.

Verwendet wird es via Command Line - eine Anleitung dazu findet sich eh auf der Seite unter "Getting Started". 

Es hat einige Funktionen, ich verwende es aber immer auf eine Art und Weise: Um ein Dokument von .md (Markdown) zu .docx zu konvertieren, würde ich schreiben: ```pandoc -s -o output_name.docx input_file.md```

Mehr braucht es nicht. Dazu muss man natürlich im Directory sein, wo das Input File liegt, oder es halt den genauen Pfad spezifizieren.