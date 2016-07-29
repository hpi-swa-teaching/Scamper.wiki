## Scamper
### class:
`open` Opens Scamper and displays the starting page

### instance:
`jumpToAbsoluteUrlAsync: urlText` Asynchronous request of a web document.
`addToBookmark` Adds the current url to the bookmarks.
`openNewTab` Opens a new tab.

## WebPageMorph
`show` Displays a loaded web document as a collection of multiple morphs.

## ScamperWorker
### class:
`task: morphs from: aScamper` Creates a new ScamperWorker with a task and a recipient

### instance:
`start` Starts the ScamperWorker to work on the task.

## BrowserUrl
### class:
`getlocalContentsforBrowser: aBrowser` Loads Scamper internal resource.