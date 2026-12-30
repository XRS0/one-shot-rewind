# Update an existing checkout

## Supplied conversation

> **User** · In Cart.tsx add a quantity stepper and a coupon field. Keep the current onChange signature.
>
> **Assistant** · I used an animation library for the stepper.
>
> **User** · Why did you add that library?
>
> **User** · Drop coupons. Keep the stepper, minimum quantity 1 and maximum 12. Send me the patch only. The existing price calculation stays.
>
> **User** · Reconstruct the prompt for a fresh session.

## Expected answer

```text
Update the supplied Cart.tsx to add a quantity stepper limited to 1 through 12.
Keep the existing onChange signature and price calculation. At quantity 12,
the increment control must leave the quantity at 12. Leave out coupon entry.
Deliver only the patch against the supplied file.
```

Attach the original Cart.tsx. Include its imported type definitions if the callback signature is defined elsewhere.

The animation library was an implementation choice. The question about it did not impose a new ban. An empty-session rebuild would lose the existing contract.
