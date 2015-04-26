### Responsive Design
![](http://j4p.us/image/452p1x1B1B1A/Screen%20Shot%202015-04-25%20at%2010.52.10%20PM.png)

`eureka.js` is designed HTML &amp; mobile first and works well with modern smartphones.

### Accessible `<select>` components
One of the challenges of approaching `eureka.js` with [HTML-first](http://markup.tips/html-ftw) design principles was translating the familiar functionality of the "tree" sidebar on a mobile device. When designer an HTML-first component there is usually a tag or two you simply couldn't do without, in that case that was the `<optgroup>` tag. Using `<optgroup>` we can give our users a way to easily navigate to any&nbsp;directory.

![](http://j4p.us/image/0c0W1u0P1T0s/Screen%20Shot%202015-04-25%20at%2010.53.21%20PM.png)
`<optgroup>` is used by `eureka.js` on mobile and when the sidebar area is closed

### Prioritizing Focused Items
Whenever a media items receives focus it is allowed to occupy more space than the other items. Items can receive focus from being tapped, clicked, or tabbed to using [keyboard shortcuts](https://github.com/jpdevries/eureka#keyboard-shortcuts).

#### Focused Item on the iPhone 6.
(thumb view)
![](http://j4p.us/image/142S1x2i1w2f/Screen%20Shot%202015-04-25%20at%2010.59.21%20PM.png)

#### Focused item on the iPad
![](http://j4p.us/image/441y0m0h0F2v/Screen%20Shot%202015-04-25%20at%2011.00.47%20PM.png)

#### Focused item on Safari OS X
![](http://j4p.us/image/1X0Y2L1D2S3C/Screen%20Shot%202015-04-25%20at%2011.02.07%20PM.png)

## Collapsable Sidebar
Wider viewports leverage a Media Source component that features a `<select>` to change the current media source and a basic "tree" component to browse the current media source. This sidebar can be collapsed to allow the Media Content area to take up more space. When the sidebar is collapsed, alternate components are displayed that mimic the functionality of the sidebar in a simpler way.

#### Sidebar open
![](http://j4p.us/image/1O3X2j1X3k2k/Screen%20Shot%202015-04-25%20at%2011.06.37%20PM.png)

#### Sidebar closed
![](http://j4p.us/image/343W11213K3F/Screen%20Shot%202015-04-25%20at%2011.09.29%20PM.png)

## Multiple Views
Eureka currently supports up to four different views for browsing media. The default "table" view allows name, dimension, file size, and edited on information to easily accessed and even sorted on. Additionally, focused media items will show contextual options to do things like choose or rename the item.

#### Eureka Table View
![](http://j4p.us/image/271f2g0N3J3q/Screen%20Shot%202015-04-25%20at%2011.11.25%20PM.png)

#### Eureka Thumb View
![](http://j4p.us/image/1Q240B3z2C26/Screen%20Shot%202015-04-25%20at%2011.11.43%20PM.png)

#### Eureka Grid View
![](http://j4p.us/image/1n1A1t0w2c0X/Screen%20Shot%202015-04-25%20at%2011.11.59%20PM.png)

#### Eureka Sliver View
![](http://j4p.us/image/1n3k1s1r0m22/Screen%20Shot%202015-04-25%20at%2011.12.37%20PM.png)