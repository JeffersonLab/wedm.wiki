- [Rendering](#rendering)
- [Fonts](#fonts)
- [Mouse Events](#mouse-events)
- [Invisible Elements](#invisible-elements)
- [Stacking Order](#stacking-order)
- [CALC Expressions](#calc-expressions)
- [Color Rules](#color-rules)

# Rendering
Native web technologies are extremely flexible and there are multiple ways in which EDM screens could be rendered in a web browser.  Modern web standards support both immediate mode rendering via the HTML 5 Canvas and retained mode rendering via both HTML and SVG elements.  The wedm implementation uses retained mode rendering with HTML and SVG to leverage as much existing web scaffolding/infrastructure as possible such as the ability to style via Cascading Style Sheet (CSS) rules and interact and respond to events on elements via JavaScript.  Another reason: The lead developer is very familiar with manipulating the Document Object Model (DOM) - the scene graph / retained object model and not as proficient with manipulating a canvas or creating a custom system to track and manage the state of objects represented on the canvas.  The wedm implementation in a nutshell is each EDM object is converted to either an HTML div or SVG element and positioned in an absolute layout.

# Fonts
Fonts are platform dependent.  This creates challenges with providing properly sized screen text on a screen of absolutely positioned elements.  To overcome this wedm dynamically resizes all fonts on the client web browser at runtime to fit within their bounding box.

# Mouse Events
The EDM mouse event model differs from the model in web browsers.  In EDM mouse events are propagated to all elements in a stack of elements at a given point.  In JavaScript mouse event handling depends on how the element is positioned and only the top most absolutely positioned element receives mouse events; events are only propagated up a direct hierarchy to parent elements (or down to child elements depending on bubble vs capture setting) if their position is static (default / normal document flow).  To overcome this wedm top most element event handlers must search for elements underneath and manually propagate mouse events to these other elements.  EDM screen designers at JLab like to stack buttons on each other so that what appears like clicking one button is actually clicking multiple.  Also, stacking Related Displays with the "invisible" attribute is also common such that clicking on a shape results in a new screen or screen menu.

# Invisible Elements
There are many ways to make elements invisible in HTML / SVG.  However, in EDM invisible elements still respond to mouse events.  This means we cannot use style rules such as "display: none" or "visibility: hidden".  Instead we must set the border, background, and foreground color to fully transparent.

# Stacking Order
In both EDM and HTML / SVG the order the element appears in the document from top to bottom determines the stack order.  However, EDM will move an element to the top of the stack each time it redraws an element.  This includes drawing the outline around a Related Display element on hover or each time a PV update results in a new background, border, or other graphical change.  This always draw on top behavior remains an outstanding difference, but is addressed partially for related displays: all invisible related displays are forcibly moved to be the top-most element by setting their z-index manually - resulting in hover outline boxes generally matching what EDM does.

# CALC Expressions
The ability to execute expressions can be accomplished in JavaScript using the eval statement, but the expression syntax differs between EDM and JavaScript.  To overcome this EDM CALC expressions are transformed via character substitution to JavaScript friendly expressions.  The following substitutions are currently used:  

| EDM | JavaScript |
|-----|------------|
| = | == |
| # | != |
| and | && |
| or | \|\| |
| abs | Math.abs |
| min | Math.min |
| max | Math.max |

# Color Rules
Color rules are handled similar to CALC expressions in that character substitution is used to prepare the expression for evaluation using JavaScript eval.  However, the color rule operands are implicit and the format is of a conditional statement.  In order for the rules to be evaluated explicit operands are inserted and the expression is converted to a JavaScript switch statement.