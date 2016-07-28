## Scamper
Soll eine neue Webseite besucht werden, wird zuerst `jumpToAbsoluteUrlAsync: urlText`, mit der URL der neuen Webseite aufgerufen. `jumpToAbsoluteUrlAsync: urlText` ruft einerseits `downloadFromUrlAsync: aUrl` auf, um das Webdokument runter zu laden und `displayDocument: mimeDocument` um das Dokument anzuzeigen.

## WebPageMorph
In `Scamper >> displayDocument: mimeDocument` wird die `show` Methode des WebPageMorphs aufgerufen. Diese prozessiert das geladene Dokument und lädt ggf. Bilder nach. Dieses geschieht mittels der `startDownloadingMorphState: morphs` Methode.

## ScamperWorker
In `WebPageMorph >> startDownloadingMorphState: morphs` müssen mehrere Worker erstellt werden, die das Laden der fehlenden Inhalte erledigen. Mittels der Klassenmethode `task: morphs from: aScamper` werden die Worker erstellt und mit `start` gestartet.