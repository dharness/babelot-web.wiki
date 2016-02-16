# Styles

The Babelot web-app is small now, but it is certain to grow rapidly. Once the initial version is out features will be added modularly, one small, concrete piece at a time. Our styles should be written in this same way. Please follow the guides found at https://smacss.com/book for details about how to structure styles. If you come to a crossroad, keep these 2 things in mind:

## Rules 
1. Prioritize the ability to easily change, move, or reuse this style later
2. Prioritize the ability of people to find this code later in case you move to Ireland and have spotty wifi or die or something

## Why don't you just use Bootstrap?

Our app will look nothing like the bootstrap styles. Almost all of them would have to be overwritten anyway, so to keep our initial loading time down, let's just not include them at all.

**But what about their awesome grid?!**

You're right - it is awesome. But, what is more awesome is the new CSS attribute flexbox https://css-tricks.com/snippets/css/a-guide-to-flexbox/

It will do everything bootstrap's grid system will do but completely in your control, so you understand exactly what styles are being applied.