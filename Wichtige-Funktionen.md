### Scamper
class:
open

instance:
jumpToAbsoluteUrlAsync: urlText
* downloadFromUrlAsync: aUrl
* displayDocument: mimeDocument

addToBookmark

openNewTab

### WebPageMorph
show
* startDownloadingMorphState: morphs

### ScamperWorker
class:
task: morphs from: aScamper

instance:
start

### BrowserUrl
class:
getlocalContentsforBrowser: aBrowser