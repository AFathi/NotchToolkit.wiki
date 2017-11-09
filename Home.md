**Framework**
# NotchToolkit
Enabling developers to use the iPhone X notch space in creative ways.

***

## Overview
The NotchToolkit framework is built using Apple's [UIKit](https://developer.apple.com/documentation/uikit) to create a [`UIView`](https://developer.apple.com/documentation/uikit/uiview) subclass, [`NotchBar`](https://github.com/AFathi/NotchToolkit/wiki/NotchBar) that tracks the iPhone X notch in all orientations. Additionally, the `NotchBar` can be configured using variables supported in the framework.

![NotchImageView Preview](http://ahmedbekhit.com/magic_notch_img.gif)![NotchToolbar Preview](http://ahmedbekhit.com/toolbar_preview.gif) 

## Topics
### Classes 
`class` [NotchImageView](https://github.com/AFathi/NotchToolkit/wiki/NotchImageView)

_The `NotchImageView` is the class that handles initializing and configuring a `NotchBar` with a `UIImage`, initializing the protocols, and triggering protocols when an events are changed._

`class` [NotchToolbar](https://github.com/AFathi/NotchToolkit/wiki/NotchToolbar)

_The `NotchToolbar` is the class that handles initializing and configuring a `NotchBar` with a `UICollectionView`, initializing the protocols, and triggering protocols when an events are changed._

`class` [NotchBar](https://github.com/AFathi/NotchToolkit/wiki/NotchBar)

_The `NotchBar` is the class that handles drawing the notch bezier path, mode, height, background color, corner radii, animation intervals, and the visibility of the view._

### Protocols 
`protocol` [NotchToolbarDelegate](https://github.com/AFathi/NotchToolkit/wiki/NotchToolbarDelegate)

_The `NotchToolbarDelegate` protocol defines the methods that handle events related to device orientation changes and tool icons selection._
### Reference
[NotchToolkit Enumerations](https://github.com/AFathi/NotchToolkit/wiki/NotchToolkit-Enumerations) 