# Creating a Jot Theme

Jot can easily be customized by creating a theme.  At minimum, a Jot theme must include a **main.css** file.  Jot will load this file into the web view apply its CSS to the editors UI.  You may also bundle up additonal assets such as images and font files along with your theme.

## Component Class Names
Jot is compirzed of three main components, **Editor**, **Preview**, **StatusBar**.  Each component has additonal components within them that are also avaiable for styling.

### Editor Component
This is the main component where the user inputs their markdown content.

#### Class Names
```css
.editor {} Container around user input
.editor .user-input {} Actual user input
````

### Preview Component
Area where the markdown content from the editor is displayed formated.

#### Class Names
```css
.preview {} Container around the content
```
*In addition to the container class above you can style the actual rendered content as well.  Just style out header, paragraph, code (etc) elements within the `.preview` component.*

### Status Bar Component
Information and action buttons related to the active document are rendered in this component.

```css
.status-bar {} Container around the status bar elements
.status-bar .preview-button {} Default preview action button
.status-bar .preview-open {} Applied when the preview element is open
```
