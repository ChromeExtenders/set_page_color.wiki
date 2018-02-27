# Static image

For simple applications, use static image.

# Canvas element

For animated icons, use canvas element.

# Methods
## manifest
```
      {
        "name": "My extension",
        ...
        "browser_action": {
          "default_icon": {                    // optional
            "16": "images/icon16.png",           // optional
            "24": "images/icon24.png",           // optional
            "32": "images/icon32.png"            // optional
          },
        },
        ...
      }
```
## browserAction.setIcon
`chrome.browserAction.setIcon(object details, function callback)`
Sets the icon for the browser action. The icon can be specified either as the path to an image file or as the pixel data from a canvas element, or as dictionary of either one of those. Either the path or the imageData property must be specified.