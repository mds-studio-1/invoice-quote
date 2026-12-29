# The invoice

Turn an accepted offer or a finished job into an invoice text ready to copy. The user can put it into their invoicing program,
or get it as a document with the company logo, see `design.md`. For currency, formats and tax names see `countries.md`.

## Collect the facts
Take everything already in the conversation, the accepted offer and the business card. Ask for the rest in one numbered list,
so the user can answer line by line. The five-question limit does not apply here.

| Needed | Note |
|---|---|
| Seller | name or company, address, tax or registration number if they use one |
| Client | name or company, address, client's tax number or order number if they need it |
| Invoice number | the user gives it. Never make one up or continue a series yourself |
| Dates | invoice date, date or period of the work or delivery |
| Lines | what, quantity, unit, price per unit as agreed with the client |
| Tax | rate, or "not charged" and the wording for it. Are the agreed prices with or without tax? |
| Already paid | amount, date, with or without tax, and whether it had its own invoice |
| Payment | due date or number of days, and how to pay |

- **Offer not accepted yet?** Ask before writing. With several options, ask which one the client chose.
- **Extra work** goes on the invoice only if the client agreed to it. Ask.
- **Bank details**: ask whether the user wants to give them or add them later. Later: hand over a file in which this one line can
  still be filled in, see `design.md`. It is not a gap that makes the invoice a draft. Never save bank details, client
  data or invoice numbers to the business card.
- **Missing fact**: leave a marked gap such as `[invoice number]` and list all gaps above the invoice. Never fill one with a guess.

## Calculate
Work in the smallest unit of the currency and round each result half up.

    line = quantity x price per unit
    subtotal = sum of lines - agreed discount
    tax = subtotal x tax rate
    total = subtotal + tax
    amount due = total - amount already paid

- **Prices include tax**: subtotal = total / (1 + tax rate), tax = total - subtotal. Do not add tax a second time.
  Write "incl. tax" in the heading of the price columns and call the subtotal "Net amount", so that the lines visibly add up to
  the total.
- **Several taxes on the same amount**: one line each with its own name, see `countries.md`.
- **Several tax rates**: calculate subtotal and tax for each rate. If a discount covers lines with different rates, ask how to
  split it.
- **Agreed lump sum**: if quantity x rounded unit price misses it, use one line with quantity 1 and the agreed sum.
- **Paid in advance**: subtract the amount including tax, after the tax line. If it had its own invoice, the final invoice may
  have to show that invoice and its tax. The user asks their accountant how.
- **Tax not charged**: leave out the tax line and use the wording the user gives.

## Check before showing
1. Add it up a second time from the lines. Subtotal plus tax must equal the total.
2. Compare with the accepted offer. Name every difference: extra work, discount, tax the offer did not mention, payment terms,
   a prepayment that is missing from the invoice.
3. If the offer did not say whether tax is included, ask. Do not raise the client's price silently.
4. Due date = invoice date plus the agreed days. Work it out and write the date.
5. No costs, hourly wage, margin or lowest price, unless the client agreed to pay by the hour at that rate.

## Layout
Write it in the client's language, with their usual date and number format.

    INVOICE [number]
    Invoice date: ...
    Date of work or delivery: ...

    From: [seller, address, tax number]
    To: [client, address]

    | No. | What | Quantity | Unit price | Amount |

    Subtotal: ...
    Tax [rate]: ...
    Total: ...
    Already paid on [date]: ...
    Amount due: ...

    Please pay by [date].
    Pay to: [added by the seller]
    Payment reference: [invoice number]

Leave out lines that do not apply. No sales talk in an invoice; one line of thanks is enough.

## Always say to the user
- Which facts they must confirm: invoice number, tax rate or tax wording, dates.
- Required contents of an invoice differ by country. Do not call the invoice legally complete; suggest a check with an accountant.
- Some countries require businesses to send electronic invoices in a set format. This text is not one.
- An invoice that was already sent should not be silently rewritten. The user asks their accountant how to correct it.
