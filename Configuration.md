The following is a list of how Gravity Bubbles can be configured:

####Labels

summary: 
The label has same syntax as the tooltip. If you use "{}" string as template, the component will try to extract value of name property of item data. The labels will auto show depending on the width of text and diameter of bubble.

Also label can do an split if you use a new line "{name}\n{description}" to take advantage of available space. 

future:
I hope to do same with spaces, dash, underscore, to apply same logic to more complex texts.

example: 
[labels](https://jsfiddle.net/leoflores/6cLpuL7j/)