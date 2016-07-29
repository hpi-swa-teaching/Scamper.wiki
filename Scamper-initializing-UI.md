## Scamper

The whole user interface gets defined in Scampers 'morphicWindow' which creates and returns a morphic window. `morphicWindow` itself consists of four UI components. The `buttonRowPane`, `urlEditPane`, `webContentsPane` and `statusPane`. `morphicWindow` calls each of them and adds the returning components to itself.