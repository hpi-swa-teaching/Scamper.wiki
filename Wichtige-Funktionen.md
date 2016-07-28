## Scamper
### class:
`open` Öffnet Scamper auf der Startseite

### instance:
`jumpToAbsoluteUrlAsync: urlText` Asynchroner aufruf eines Webdokuments. Bestehend aus:
* `downloadFromUrlAsync: aUrl` Lädt und speichert das Dokument.
* `displayDocument: mimeDocument` Prozessiert das Dokument und zeigt es dem User an.

`addToBookmark` Speichert das aktuell angezeigte Dokument unter Lesezeichen.

`openNewTab` Öffnet einen neuen Tab, welcher die Startseite anzeigt.

## WebPageMorph
`show` Öffnet das Dokument.
* `startDownloadingMorphState: morphs` Lädt zusätzliche Inhalte, z.B. Bilder, nach.

## ScamperWorker
### class:
`task: morphs from: aScamper` Erstellt einen neuen Worker mit einem Task und einem Empfänger.

### instance:
`start` Startet die Aufgabe des Workers

## BrowserUrl
### class:
`getlocalContentsforBrowser: aBrowser` Lädt Browser internes Dokument