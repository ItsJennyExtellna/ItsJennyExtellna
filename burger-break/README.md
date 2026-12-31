# The Burger Break

**A design case study in HTML, CSS and SVG**  
[See the finished page](https://jennyextellna.co.uk/burger/) · [Jump to the receipt](https://jennyextellna.co.uk/burger/#ticket) · [Back to my profile](https://github.com/ItsJennyExtellna)

“Plain” sounds like a perfectly good way to order a burger until someone takes the lettuce and onion off as well. I wanted to show exactly what I meant, and see how far I could take the joke on a single web page.

## One order, two ways to read it

![Numbered layers of a burger beside the four matching ingredient descriptions.](images/layers.jpg)

I separated the ingredients in an SVG illustration. The numbers beside the layers match an ordered list, so you can follow the diagram from the top of the bun down to the beef.

The list also works on its own. It names each ingredient and explains why it matters, right down to getting the lettuce out to the edges. I kept the drawing out of the screen reader’s reading order so the numbers don’t get announced twice.

## The receipt is text

![A café receipt alongside the explanation of why Jenny never orders a plain burger.](images/receipt.jpg)

The receipt looks like a slip of paper, but you can select the text. I used an HTML description list for the pairs: ingredient on the left, choice on the right. CSS handles the dotted lines and the dashed edges.

On a wide screen, the receipt sits beside the story. On a phone, the two stack so the type can stay readable. The special request gets its own line. Definitely no ketchup.

## Try it on your phone

1. Open [The Burger Break](https://jennyextellna.co.uk/burger/) and choose **See my order**.
2. Select a line on the receipt, just as you would in a paragraph.
3. Try [larger text](https://jennyextellna.co.uk/accessibility/), then return to [the order](https://jennyextellna.co.uk/burger/#ticket) in the same tab.
4. Finish with [the three-bite review](https://jennyextellna.co.uk/burger/#review). Does the last bite still have all the toppings?

[Explore the other case study: Blackpool on foot](https://github.com/ItsJennyExtellna/ItsJennyExtellna/tree/main/blackpool-on-foot)
