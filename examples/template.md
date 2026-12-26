# Extract a reusable recipe

## Supplied conversation

> **User** · Make a printable A4 menu for Kestrel Café using the attached prices.csv. Keep the section order from the file.
>
> **Assistant** · I tried three layouts.
>
> **User** · Use the second one, please. Add a vegetarian mark. Actually, make that vegan and only mark items explicitly flagged vegan.
>
> **User** · Give me a template I can reuse for any café. The three mockups are missing from this transcript.

## Expected answer

```text
Create a print-ready A4 menu for [CAFE_NAME] using [MENU_CSV] and the
layout in [LAYOUT_REFERENCE]. Preserve the section order, item names
and prices from the CSV. Mark only rows explicitly flagged vegan, and
include a short key explaining the mark. A row with no dietary flag must
remain unmarked. Deliver a printable menu.
```

Supply the café name, the CSV with dietary flags and the selected second layout or a description of it.

The conversation identifies the chosen layout by position. Inferring its columns, typography or color would invent requirements. The final change narrows the dietary label and leaves the paper size intact.
