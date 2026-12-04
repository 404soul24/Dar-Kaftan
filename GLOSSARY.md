# Dar Kaftan Storefront

A portfolio demo of a Moroccan kaftan shop. It presents a catalogue, lets a
visitor assemble a cart, and ends in an order summary handed off by email or
WhatsApp. Nothing is sold, charged, or stored on a server.

## Language

### Catalogue

**Kaftan**:
A full-length Moroccan robe with a front opening, sold in this demo in one cut
per named style. Each **Kaftan** has a name, a colourway set, sizes S–XL, and a
price.
_Avoid_: dress, robe, thobe, djellaba

**Catalogue**:
The complete, fixed list of **Kaftans** shown by the demo.
_Avoid_: inventory, stock, collection

**Colourway**:
A named colour option of a **Kaftan**, with a display name and a swatch colour.
_Avoid_: variant, colour, option

**Size**:
One of S, M, L, XL for a **Kaftan**.
_Avoid_: fit, dimension

**Price**:
The illustrative amount in MAD attached to a **Kaftan**, with an approximate
EUR and USD display. Prices are not quotes and no payment is taken.
_Avoid_: cost, rate, quote

### Buying

**Cart**:
The visitor's client-side selection of **Cart lines**, kept in browser storage
and never sent to a server.
_Avoid_: basket, bag

**Cart line**:
One **Kaftan** in one **Colourway** and one **Size**, with a quantity from 1 to 9.
Two lines are the same line when all three match.
_Avoid_: item, entry, row

**Order summary**:
The read-only list of **Cart lines**, quantities, and total shown at checkout,
followed by the **Handoff**. It is not an order and creates no record.
_Avoid_: order, purchase, receipt

**Handoff**:
The action that opens the visitor's email client or WhatsApp with the **Order
summary** prefilled. The demo cannot confirm that a message was sent.
_Avoid_: checkout, submit, payment

### Presentation

**Demo notice**:
The visible statement that the site is a portfolio piece, prices are
illustrative, and no order is processed.
_Avoid_: disclaimer, banner

**Credit**:
The photographer, source page, and licence recorded for a stock photograph.
_Avoid_: attribution, source note

**Portfolio listing**:
The owner's separate page that links to this demo. It is not part of this repo.
_Avoid_: gallery, index
