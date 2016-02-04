## Why it is not advised to use innerHTML in JavaScript  

The correct answer is that in certain situations you should use innerHTML, and in other situations you should use appendChild. Here's when to use innerHTML or appendChild:

Use innerHTML when you're setting text inside of an HTML tag like an anchor tag, paragraph tag, span, div, or textarea.

Use appendChild() If you're trying to add new DOM elements inside of another DOM element.