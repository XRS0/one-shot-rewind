# Recreate a specific result

## Supplied conversation

> **User** · Create orders.html with a chart and search. Include sample orders PO-17 and PO-41.
>
> **Assistant** · I'll add a charting library and load the sample rows from a test API.
>
> **User** · Can the search match a partial ID?
>
> **User** · Drop the chart. Keep search and make the whole file work offline. Typing 41 should show only PO-41.
>
> **User** · Give me the single prompt I should have started with.

## Expected answer

```text
Create one self-contained orders.html file with a searchable order table.
Embed two sample orders, PO-17 and PO-41, and filter by partial order ID
as I type. Entering 41 must leave only PO-41. Clearing the search restores
both rows. Leave out charts. The file must work when opened directly in a
browser without a network connection. Deliver the complete HTML file.
```

No attachments are needed.

The chart was explicitly dropped. The API and charting library were suggestions. The user preserved search and later supplied a concrete example of partial matching.
