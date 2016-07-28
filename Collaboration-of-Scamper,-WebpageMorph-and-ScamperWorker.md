## Scamper
`jumpToAbsoluteUrlAsync: urlText` requests a new web document. First it downloads the content by calling `downloadFromUrlAsync: aUrl` and then calls `displayDocument: mimeDocument` to display the downloaded document on the WebPageMorph.

## WebPageMorph
Internally `displayDocument: mimeDocument` calls WebPageMorphs `show` Method. `show` processes the loaded document and loads missing elements, like images, if necessary inside the `startDownloadingMorphState: morphs`.

## ScamperWorker
To Load the missing elements, `startDownloadingMorphState: morphs` creates a bunch of ScamperWonkers with `task: morphs from: aScamper`, giving the ScamperWorker an initial task and a recipient. After creating a new ScamperWorker, `start` gets called for each ScamperWorker to start working on the task. 