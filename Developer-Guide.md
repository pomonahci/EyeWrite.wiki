## Intro to EyeWrite UI
* Left Panel: User list, visualization control, and audio toggles.
* Main Panel: Rich Text Editor (Firepad, Code Mirror) with toolbar at the top.

## Code Organization
| Content                       | Location                                                      |
| ----------------------------- | ------------------------------------------------------------- |
| home page                     | index.html                                                    |
| document page                 | eyewrite.html                                                 |
| server file (for development) | index.js                                                      |
| basic UI styling/adjustments  | css (for stylesheets), scripts/ui-adjustments.js              |
| visualization control/toggles | scripts/visualization-control.js                              |
| voice chat functions          | scripts/voice-chat.js                                         |
| highlight styling             | scripts/highlight-styles.js, scripts/visualization-control.js |

Note: any changes made in the javascript files will likely require changes in the html files.

## Deploying
* Push changes to GitHub repo.
* Log into the HCI server (requires a VPN connection), go to the project folder in the web directory, and pull changes.