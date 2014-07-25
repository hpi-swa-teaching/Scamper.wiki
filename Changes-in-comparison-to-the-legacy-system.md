# Most important changes to the legacy system

- Integration of WebClient
- Integration of HTMCSSValidatingParser as the new HTML-/CSS-Parser
- Replacement of old HTML formatter (all in one big Morph with styles) with a new formatter that creates corresponding Morphs for the nodes in the parsing tree

## Added features:

- Support of CSS (color, style, font, basic box modeling)
- Display text with the specified font family and colors
- Better unicode support
- Improved lists
- Tables
- Inheritance of (CSS) attributes
- Backgrounds (image, color)
- Text decoration
- Many bugfixes