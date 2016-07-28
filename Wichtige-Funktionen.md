## Scamper
### class:
`open` Öffnet Scamper auf der Startseite

### instance:
`jumpToAbsoluteUrlAsync: urlText` Asynchroner aufruf eines Webdokuments. Bestehend aus:
* `downloadFromUrlAsync: aUrl` Lädt und speichert das Dokument.
* `displayDocument: mimeDocument` Prozessiert das Dokument und zeigt es dem User an.

`addToBookmark`

`openNewTab`

## WebPageMorph
`show`
* `startDownloadingMorphState: morphs`

## ScamperWorker
### class:
`task: morphs from: aScamper`

### instance:
`start`

## BrowserUrl
### class:
`getlocalContentsforBrowser: aBrowser`