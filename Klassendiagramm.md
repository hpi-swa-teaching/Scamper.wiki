![](https://raw.githubusercontent.com/HPI-SWA-Teaching/Scamper/dev/tests/Klassendiagramm.PNG)

Beschreibung der Klassen: 

Scamper: Hauptklasse, die für einen großen Teil der Funktionalität verantwortlich ist, u.a. Herunterladen von Websites, Darstellung der UI, Nutzeranwendungen.

WebPageMorph: stellt die derzeit geöffnete Website in der UI dar.

HtmlGridlayout: definiert die LayoutPolicy, die bei der Anzeige von HTML-Elementen auf dem WebPageMorph genutzt wird.


Htmlgridposition: stellt Informationen über die aktuelle Gridposition bereit.


HtmlGridSpace: stellt Informationen über die HtmlGridSpaces bereit.

ScamperButton: ein Button bereit, der für die Darstellung in der Scamper UI angepasst wurde.

BrowserUrl: verantwortlich für den Dwonload interner Websites.

ScamperWorker: verantwortlich für den Download von Elementen, die nicht komplett in der HTMLpage enthalten sind, u.a. Download von Bildern. Dies geschieht im Hintergrund.

HtmlBlockMorph: stellt eine Basisklasse, für die abgeleiteten Klassen HtmlBodyMorph, HtmlDocumentMorph, HtmlLinkMorph und HtmlTableMorph dar. Diese entsprechen HtmlDOMNodes. Sie bilden die Struktur der HTMLpage als Morphs ab, die vom WebPageMorph dargestellt werden können.

HtmlInlineMorph: stellt Textelemente einer Websites als TextMorph dar.