# Most important changes to the legacy system

- Integration of WebClient
- Integration of HTMCSSValidatingParser as new HTML-/CSS-Parser
- Replacement of the old HTML formatter (which put all HTML-DOM-nodes in one big Morph with styles) with a new formatter that creates a correspondig submorph-hierarchy for the HTML-DOM-nodes.

## Added features:

- Bookmarks support
- Multiple Tabs support
- Support for Cascading Style Sheets
- Inheritance of CSS attributes
- Font formatting (color, style, family, decoration)
- Backgrounds (image, color)
- Basic Box Model support
- Better unicode support
- Improved lists
- Improved scrolling
- Improved form submitting
- Tables
- Many bugfixes