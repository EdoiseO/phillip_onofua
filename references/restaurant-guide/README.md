# Restaurant Guide interaction references

These are offline previews for the Restaurant Guide case study in my portfolio. Each HTML file contains both views, all the Android captures, the Pixel frame, and the fonts. Download either file and open it directly in a browser. No build or server is needed.

| Start here | What to try |
| --- | --- |
| [Follow one saved place](./follow-one-saved-place.html) | Tap **+**, fill in The Fry with a tap, choose the storefront, set a rating, and save. Open **Edit** to add a tag. **Remove** lets you cancel or confirm. |
| [Five stars, ten choices](./five-stars-ten-choices.html) | Tap or drag across the row. You can also use the arrow keys, Home, and End. **Try it in the walkthrough** carries your selection into the form. |

The walkthrough uses guided steps and sample text. Nothing is written to the Android app.

On the first visit, the **+** in the instruction and the phone’s add button pulse together. Tap either one, then choose **Start over**. Only the phone button should pulse now. Reloading resets the walkthrough, but the browser remembers the first tap when local storage is available. With reduced motion enabled, both highlights stay still.

For the portfolio build, use the [Figma case study](https://www.figma.com/design/RYtaMatsm0ejS71YcamffN/Phillip-Onofua-Portfolio-Directions?node-id=160-4611) for the page layout and copy. These files show the interactions. The rating example uses Android captures from [the Kotlin revision used for the rating control](https://github.com/EdoiseO/COMP3074-RestaurantGuide/blob/c138743b9a674fabc77ddbe101a79234c3e6d80d/app/src/main/java/ca/gbc/comp3074/p12/restaurantguide/data/RestaurantRating.kt). The Fry is the example restaurant.
