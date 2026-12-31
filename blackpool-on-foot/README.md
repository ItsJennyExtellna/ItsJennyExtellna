# Blackpool on foot

**An illustrated walk from Blackpool to Cleveleys**  
[Read the walk](https://jennyextellna.co.uk/walking) · [Jump to Bispham Station](https://jennyextellna.co.uk/walking#bispham) · [Try the reading controls](https://jennyextellna.co.uk/accessibility/)

If I sent you a link saying “Meet me under the clock”, I’d want it to take you straight to Bispham Station. You shouldn’t have to scroll past Blackpool Tower, North Pier and the Cabin Lift to get there.

![Desktop view of the walking story with Bispham Station highlighted in the chapter list and Jenny beside the station clock.](images/bispham.jpg)

## Five stops, one page

I moved the full walk off the homepage and gave each stop a permanent link. The homepage now offers a few places to join the story. On the walk itself, a chapter list stays beside the text on wider screens and moves above it on a phone.

The links are ordinary HTML anchors. JavaScript adds a highlight as you scroll and sets `aria-current="location"` on the active link. If JavaScript is off, the links still work. I also kept the old homepage bookmarks working for readers who saved them before the move.

## Reading on a phone

<p>
  <img src="images/settings.jpg" width="42%" alt="Mobile accessibility page with larger text, higher contrast and instant scrolling selected.">
  <img src="images/cleveleys.jpg" width="42%" alt="The Cleveleys chapter with those settings applied, showing Jenny and Mary’s Shell at sunset.">
</p>

I wanted a reader to be able to change the text size once and carry on walking. I used `sessionStorage` so the settings follow them between pages in the same tab without requiring an account.

## Try it yourself

1. Open [Accessibility](https://jennyextellna.co.uk/accessibility/), choose **Larger text** and switch off smooth scrolling.
2. In the same tab, choose **Walking** from the menu and jump to **Cleveleys**.
3. Check that the text stays large and the jump is immediate. Go back to Accessibility and choose **Reset settings** to restore the defaults.

I checked chapter navigation with a keyboard, tested the walk with JavaScript off and verified that the reading controls carried over on a narrow screen.

Built with HTML, CSS and JavaScript. This folder contains the case study and screenshots only. [Contact Jenny](https://jennyextellna.co.uk/contact/).
