# The document with the company logo

The offer and the invoice can be handed over as a finished document that looks like the owner's company. The wording comes from
`proposal.md` or `invoice.md`; this page is only about the look.

## Brand
Take it from the business card or ask once: logo, font, contact line. Never invent a logo or change its shapes.

- The look is a strict grid of four equal columns on white paper: large logo top right, small plain labels, all facts in a
  typewriter-style font, thin lines, a lot of empty space, totals at the bottom right. No filled boxes, shadows or decoration.
- **Black on white, always.** Logo, text and lines are pure black. No accent colour, no grey, whatever the company colours are.
  Weight and space show what matters.
- **Logo in black**: remove its background, set every shape to black and trim the empty margin. White letters on a dark ground
  become black letters on white. Parts that were told apart only by colour must stay readable; keep the gaps between them
  open. For a pixel picture use its shape as a mask. If the shape does not survive in black (photo, shading, letters inside a
  filled area), show the owner the result and ask for a one-colour version.
- The logo sits inside the document itself, so nothing is missing when it is sent. It fills the width of the fourth column, or
  its height if it is tall. Without a logo set the company name large in the same place.
- Colour only if the owner asks for it in so many words.
- Use fonts that are on the user's device. Load nothing from the internet.

## Make the file
Use what this conversation allows, in this order:
1. A PDF, or a Word file if the owner wants to change it later.
2. One web page file built from the frame below, which the user opens and prints to PDF.
3. No files possible: give the clean text and say so.

Printing a web page to PDF: switch off the browser's own header and footer, keep the scale at 100 %.

**A line the owner fills in later**, such as bank details: hand over the web page file, not a PDF, and make only that line
editable: `<span contenteditable="true" style="display:inline-block; min-width:60mm">&nbsp;</span>`. The owner opens the file,
types the line and prints it to PDF. Say this in one sentence. A Word file works too.
Give the short text for a message as well. The client reads it first and the document is attached to it.
Put no notes to the owner, gaps or costs into the document, comments and file properties included. If a required fact is
missing after asking twice, name the file a draft and tell the owner what is missing.

## Frame
This is the invoice. Change the paper size and the text; keep the order. Put the logo in place of the element
`name`. Letter paper: `--page` 259mm, `--col` 46mm. Leave out what does not apply.

For an offer keep the same frame and change three things:
- Top line: date, valid until, then the word for "Quote" as a label with the client's task under it in one or two sentences,
  class `w2` or wider. The kind of document must always be readable, also on an invoice. Add the offer number if there is one.
- Table: option, what you get (class `w2`), price. Mark the recommended option with the class `pick`.
- An order with several items instead of options: one row per item, then the total in one line `sum total` under the rows. If tax is
  shown, use three lines there: net, tax, total. The terms follow at the bottom.
- Instead of the totals: one line of the class `terms` each for time, corrections, payment, not included, and the next step
  last with `terms next`.

Take the labels from `languages.md`. Set `lang` to the client's language, and for languages written from right to left add `dir="rtl"`
to the `html` element and swap the side margins: `@page` margin 9mm 22mm 10mm 8mm. For scripts that a typewriter-style font
stretches or lacks (Arabic, Hindi, Chinese and others) set `--data` to `var(--label)`.

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>Invoice</title>
<style>
:root { --col: 45mm; --page: 277mm;
  --label: "Helvetica Neue", "Segoe UI", Arial, sans-serif;
  --data: ui-monospace, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace; }
[dir="rtl"] { --data: var(--label); }
@page { size: A4; margin: 9mm 8mm 10mm 22mm; }
* { box-sizing: border-box; margin: 0; }
body { font: 9.5pt/1.4 var(--data); color: #000; background: #fff; min-height: var(--page); display: flex;
  flex-direction: column; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
.grid { display: grid; grid-template-columns: repeat(4, var(--col)); }
.grid > * { padding-inline-end: 4mm; overflow-wrap: break-word; }
.w2 { grid-column: span 2; }
small, footer { font: 7.5pt/1.4 var(--label); }
small { display: block; }
header { min-height: 74mm; }
header .to { grid-column: 1 / 4; padding-top: 37mm; }
header .to small { margin-bottom: 1.5mm; }
header .logo { padding: 0; }
header .logo > * { display: block; width: 100%; height: auto; max-height: var(--col); }
header .name { font: 700 22pt/1.05 var(--label); }
.meta { margin-bottom: 13mm; }
.head { padding-bottom: 1.5mm; border-bottom: .5pt solid #000; margin-bottom: 2.5mm; }
.row { margin-bottom: 5mm; break-inside: avoid; }
.end { margin-top: auto; padding-top: 8mm; break-inside: avoid; }
.sum { display: grid; grid-template-columns: var(--col) var(--col); width: calc(2 * var(--col)); margin-inline-start: calc(2 * var(--col));
  padding: 2mm 0; border-top: .5pt solid #000; }
.sum.total { border-block: 1pt solid #000; font-weight: 600; }
.terms { display: grid; grid-template-columns: var(--col) 1fr; width: calc(3 * var(--col)); margin-inline-start: var(--col);
  padding: 2mm 0; border-top: .5pt solid #000; }
.terms.next { border-block: 1pt solid #000; font-weight: 600; }
footer { margin-top: 17mm; min-height: 14mm; }
@media screen { body { width: 210mm; margin: 0 auto; padding-block: 9mm 10mm; padding-inline: 22mm 8mm; min-height: 297mm; } }
</style>
<header class="grid">
<div class="to"><small>Seller, street, city</small>Client<br>Street<br>City</div>
<div class="logo"><div class="name">Company</div></div>
</header>
<div class="grid meta"><div><small>Date</small>...</div><div><small>Date of delivery</small>...</div><div><small>Invoice no.</small>...</div><div><small>Pay by</small>...</div></div>
<div class="grid head"><small>What</small><small>Quantity</small><small>Unit price</small><small>Amount</small></div>
<div class="grid row"><div>Line</div><div>0</div><div>0</div><div>0</div></div>
<div class="end">
<div class="sum"><div>Subtotal</div><div>0</div></div>
<div class="sum"><div>Tax and rate</div><div>0</div></div>
<div class="sum total"><div>TOTAL</div><div>0</div></div>
</div>
<footer class="grid"><div>Company</div><div>Address and contacts</div><div class="w2">Tax number, where to pay</div></footer>
</html>
```

## Check before handing over
Open the finished file and look at it if you can. Otherwise ask the user to look.
- Same amounts, names and dates as in the text? No cut-off words, no nearly empty last page?
- Sharp in print? The page is made for paper; on a phone the client reads the short message.
- Company name, contacts, date and how long the offer is valid are there?
