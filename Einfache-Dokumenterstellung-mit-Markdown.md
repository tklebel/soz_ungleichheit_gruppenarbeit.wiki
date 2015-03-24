Hier ein paar Hinweise, wie Markdown funktioniert, und warum es cool ist, und wie ich es verwende.

Markdown ist eine *Markup*-Sprache. Ähnlich wie LaTeX schreibt man also, was man sehen möchte (WYSIWYM -> what you see is what you mean), anstatt Dinge per Klick zu formatieren (WYSIWYG -> what you see is what you get).

Die Vorteile von Markdown (aus meiner Sicht):

- es ist Open Source, und Plain Text, ich kann es also mit jedem Gerät immer und überall lesen, ich brauche dazu keine spezielle Software.
- es lässt sich leicht in andere Formate transformieren (HTML fürs Web, PDF für Handouts, LaTeX um es dann weiter zu optimieren)
- hier auf GitHub wird es standardmäßig gerendert, fürs Arbeiten mit Git und GitHub ist es also eine logische Entscheidung
- (Für mich: Es lässt sich gut mit der Statistiksoftware R verbinden.)

Ein gutes Cheat-Sheet mit den Befehlen findet sich [hier](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet). Bei der Verwendung von pandoc lässt sich auch LaTeX direkt im Dokument verwenden...


----------

Als Editor verwende ich [Sublime Text 3](http://www.sublimetext.com/3). Nach der Installation sollte man [Package Control](https://packagecontrol.io) installieren, dann kann man ganz einfach Erweiterungen installieren. Nach der Installation von PackageControl kann man über ```CMD + Shift + P``` bzw. ```Strg + Shift + P```  die Command Palette erreichen, wo man einfach anfängt *install package* zu tippen. Nach einmal *Enter* lädt es alle verfügbaren Packages. Damit installiert man die beiden nachfolgenden Pakete.

Erstens verwende ich [MarkdownEditing](https://packagecontrol.io/packages/MarkdownEditing) für besseres Syntax-Highlighting, sowie das wichtige Feature, dass man ein oder mehrere Worte markieren kann, dann ```*``` drückt, und es stellt einen Stern vorne, und einen hinten dran (ein Stern ist für kursiv, zwei für Fett). Damit wird das Arbeiten viel leichter.

Wenn man [Markdown Preview](https://github.com/revolunet/sublimetext-markdown-preview) verwendet kann mit ```CMD + B``` bzw. ```Strg + B``` sofort ein HTML-Dokument erstellen. Ansonsten geht es mit Pandoc, das ich in einem andere Artikel beschrieben habe.