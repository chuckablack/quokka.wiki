### Overview

The quokka UI is written using the React-JS framework, and as such, it is written as a combination of HTML and JavaScript.

The following image shows a high-level overview of the the components at play in the quokka UI:

[[images/quokka-ui-arch.png]]

### Two sources: web pages and data

As can be seen in the diagram above, the quokka UI gets information from two sources:

* The UI page side on the right of the diagram, where a component called 'nodejs' runs, and serves up the web pages of HTML and JavaScript code.
* The quokka data side on the left, where quokka is running, and is providing a REST API by which the quokka UI gets the data to fill the tables, charts, etc. that are part of the UI.

The "UI pages" side of things provides the framework for the UI, meaning this 'react' portion (originally contributed as open source from facebook), plus components to create the UI look and feel from 'material-ui' (originally contributed as open source from google), plus my JavaScript code, in the form of react components that are part HTML/CSS, and part JavaScript.

The "quokka REST API" side of things provides "endpoints" (URLs) that generally return data that will be used to fill the pages mentioned above. 