# GIFTS-4-U Control Tower · Must-Have User Stories

User stories for the **Must-have functional requirements** in [UVC-Requirements.md](UVC-Requirements.md), checked against the SCM Control Tower event flow · 5 December 2026

## About this document

- **Part 1** has one or more stories for each Must-have FR (34 FRs).
- **Part 2** has extra stories for event-flow steps that no Must-have FR covers.
- **Part 3** has two coverage tables: Must-have FR → stories, and event-flow step → stories. Every step in the event flow is covered by at least one story.

Roles follow the agreed role list: GIFTS-4-U CEO, GIFTS-4-U Staff (including warehouse staff), Customer (Business & Individual), Customer (Business), PRINTZ, Hong Kong Novelty Goods Inc. and DHL. The requirements name the Director SCM; in this role list that is the GIFTS-4-U CEO.

### Event flow step IDs

The **Notes / Context** of each story names the event-flow steps it covers, using these IDs:

| ID | Phase | Step |
|----|-------|------|
| A1 | Order created | Webshop requests the SKU quantity from the warehouse (when a customer opens a product page, and again on the order creation page to calculate the delivery time) |
| A2 | Order created | Webshop sends order details to the warehouse |
| A3 | Order created | Webshop sends order details to the Control Tower |
| A4 | Order created | Webshop sends order details to PRINTZ (an estimate first; later updates come from the current owner) |
| A5 | Order created | Warehouse sends stock changes to the Control Tower |
| A6 | Order created | Stock change triggers either Reorder stock or Warehouse → PRINTZ |
| B1 | Reorder stock | Control Tower sends order details to Hong Kong |
| B2 | Reorder stock | Hong Kong sends order details, dimensions, route, pickup date and expected delivery date (14 days from order) to DHL |
| B3 | Reorder stock | Hong Kong sends status updates and delays to the Control Tower and DHL while preparing the order |
| B4 | Reorder stock | DHL sends status updates and delays to the warehouse and the Control Tower while transporting |
| B5 | Reorder stock | Warehouse sends stock changes to the Control Tower |
| B6 | Reorder stock | Warehouse sends a successful-reception update to DHL and the Control Tower |
| B7 | Reorder stock | Reception triggers Warehouse → PRINTZ |
| C1 | Warehouse → PRINTZ | Warehouse sends dimensions, route, pickup date and expected delivery date (1 day turnaround + 1 day transport) to DHL |
| C2 | Warehouse → PRINTZ | Warehouse sends status updates to the Control Tower and DHL while preparing the order |
| C3 | Warehouse → PRINTZ | DHL sends updates and delays to the Control Tower and PRINTZ while transporting |
| C4 | Warehouse → PRINTZ | PRINTZ sends a successful-reception update to DHL and the Control Tower |
| C5 | Warehouse → PRINTZ | Reception triggers PRINTZ → customer |
| D1 | PRINTZ → customer | PRINTZ sends dimensions, route, pickup date and expected delivery date (1 day turnaround + 1 day transport) to DHL |
| D2 | PRINTZ → customer | PRINTZ sends status updates to the Control Tower and DHL while preparing the order |
| D3 | PRINTZ → customer | DHL sends updates and delays to the Control Tower while transporting |
| X1 | Always | Webshop pulls order status updates and delays from the Control Tower when it needs them |
| X2 | Always | A stock change that crosses the threshold creates a task |
| X3 | Always | A delay update creates a task |

---

## Part 1 — Stories for Must-have functional requirements

### US-001 — Set a re-order threshold per product

**Role:** GIFTS-4-U CEO

**User Story:** As a GIFTS-4-U CEO, I want to set a re-order threshold for each product, so that blank stock is replenished before it runs out.

**Acceptance Criteria:**

- I can enter a threshold (a whole number of 0 or more) for any product, identified by its SKU.
- The saved threshold is shown next to the product’s current stock level.
- Products should have a default treshold of 0.

**Traces to:** FR6 (Must)

**Notes / Context:** Event flow A6, X2: the threshold decides whether a stock change starts the Reorder stock flow. Use case Re-Order Stock, B1. Warehouse API: Stock.Threshold. The requirement names the Director SCM; in this role list that is the GIFTS-4-U CEO.

### US-002 — See the stock level of a product

**Role:** Customer (Business & Individual)

**User Story:** As a Customer (Business & Individual), I want to see how many of a product are in stock when I open its product page, so that I know whether it is available before I order.

**Acceptance Criteria:**

- When I open a product page, the webshop requests the current quantity for that SKU from the warehouse.
- The page shows the number in stock, or “Out of stock” when the quantity is 0.
- If the warehouse does not answer, the page shows “Stock unknown” and I can still order.

**Traces to:** FR24 (Must)

**Notes / Context:** Event flow A1. Warehouse API: Stock.SKU, Stock.Quantity.

### US-003 — See the delivery time for the quantity I order

**Role:** Customer (Business & Individual)

**User Story:** As a Customer (Business & Individual), I want to see the estimated delivery time on the order creation page, based on the quantity I order, so that I know whether my gift will arrive in time before I place the order.

**Acceptance Criteria:**

- The delivery time is not shown on the product page; it is shown for each product on the order creation page.
- The delivery time is calculated from the quantity I order and the available stock (stock in the warehouse − reserved stock), requested from the warehouse when the order creation page opens.
- When the available stock covers my quantity, the time is built from the standard legs: warehouse → PRINTZ (1 day turnaround + 1 day transport), production at PRINTZ, and PRINTZ → customer (1 day turnaround + 1 day transport).
- When the available stock does not cover my quantity, the Hong Kong restocking time (14 days plus any reported supplier delay) is added.
- When I change the quantity, the delivery time is recalculated straight away.

**Traces to:** FR23 (Must)

**Notes / Context:** Event flow A1 and the leg durations in B2, C1 and D1. FR23 says “a delivery time for each product in the webshop”; the team chose to show it only on the order creation page, because it depends on the ordered quantity. Update FR23 to match. The delivery time of pre-made products (warehouse → customer) is not in the event flow; confirm with the client.

### US-004 — Order a customized product

**Role:** Customer (Business & Individual)

**User Story:** As a Customer (Business & Individual), I want to choose the size, letters and colours of a customizable product, so that the gift is personal.

**Acceptance Criteria:**

- I can only choose the sizes and colours offered for that product.
- The maximum number of letters is shown while I type, and longer text cannot be entered.
- The product cannot be added to the cart until size, letters and colours are filled in; missing fields are highlighted.

**Traces to:** FR19 (Must)

**Notes / Context:** Starts the Order created phase (A2–A4). Use case Order Custom Product, B1 and E1.

### US-005 — Order a pre-made product

**Role:** Customer (Business & Individual)

**User Story:** As a Customer (Business & Individual), I want to buy pre-made gifts that need no customization, so that I can order a ready-made gift quickly.

**Acceptance Criteria:**

- Pre-made products are labelled as such and have no customization step.
- Ordering a pre-made product does not send a production request to PRINTZ.
- Pre-made products are shipped along with the customizable ones, so that orders never get separated.

**Traces to:** FR57 (Must)

**Notes / Context:** Event flow A2, A3. The event flow describes the customized route only; the warehouse → customer route for pre-made products still needs to be added to the flow.

### US-006 — Order several products at once

**Role:** Customer (Business & Individual)

**User Story:** As a Customer (Business & Individual), I want to add several products to one order, so that I can buy everything I need in a single checkout.

**Acceptance Criteria:**

- The cart can hold several products, each with its own quantity and customization.
- Customized and pre-made products can be combined in one order.
- On the order creation page, the delivery time of the order is the latest delivery time of its products (each calculated as in US-003).

**Traces to:** FR27 (Must)

**Notes / Context:** Event flow A2–A4: the order details sent to the warehouse, Control Tower and PRINTZ contain every product of the order. Use case Order Custom Product, A1.

### US-007 — Register as a consumer or a business

**Role:** Customer (Business & Individual)

**User Story:** As a Customer (Business & Individual), I want to register as a Consumer or a Business, so that my orders are handled with the right priority.

**Acceptance Criteria:**

- During registration I must choose Consumer or Business.
- My account type is stored with every order I place.
- Orders from Business accounts are marked B2B in the Control Tower and at PRINTZ.

**Traces to:** FR22 (Must)

**Notes / Context:** Needed for A3 and A4: the account type travels with the order details so that B2B orders can be prioritised (US-014).

### US-008 — See the delivery time of my order

**Role:** Customer (Business & Individual)

**User Story:** As a Customer (Business & Individual), I want to see the expected delivery date of an order I placed, so that I can make sure someone is there to receive it.

**Acceptance Criteria:**

- The order confirmation and “My Orders” show the expected delivery date.
- Each time I open the order, the webshop requests the current expected delivery date from the Control Tower, so a delay is shown as soon as it is known.
- The date is shown in CET.

**Traces to:** FR20 (Must)

**Notes / Context:** Event flow X1: the webshop pulls status updates and delays from the Control Tower when it needs them. Control Tower API: Order.EstimatedDeliveryTime.

### US-009 — See all open orders grouped by status (frontend)

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want a live overview of all open orders grouped by status, so that I can see at a glance where work is piling up.

**Acceptance Criteria:**

- A new webshop order appears in the overview as soon as the webshop sends its details to the Control Tower.
- Orders are grouped by status, with a count per group; clicking a group lists its orders.
- Each order shows its current owner (Warehouse, Hong Kong, DHL, PRINTZ) and updates without reloading the page.

**Traces to:** FR2 (Must, raised – not yet validated)

**Notes / Context:** Event flow A3. Control Tower API: Order.Status, Order.CurrentOwner.

### US-010 — Receive production requests automatically

**Role:** PRINTZ

**User Story:** As PRINTZ, I want to receive a production request automatically when a customized order is placed, so that I can plan production before the blank items arrive.

**Acceptance Criteria:**

- A production request is sent to PRINTZ as soon as an order with a customized product is placed.
- The request first carries an estimated status and date; PRINTZ only starts production after the blanks arrive (C4).

**Traces to:** FR34 (Must)

**Notes / Context:** Event flow A4: “for PRINTZ it can send an estimate at first, then all updates will come from the current owner”. PRINTZ API: Order.GfuOrderId.

### US-011 — See all customization details

**Role:** PRINTZ

**User Story:** As PRINTZ, I want every production request to contain all customization details, so that I can produce the product without contacting GIFTS-4-U.

**Acceptance Criteria:**

- The request contains the text, images, colours, size and product specification of each item.
- The blank SKU and quantity are included.
- Customer images can be opened and downloaded at full quality.

**Traces to:** FR35 (Must)

**Notes / Context:** Event flow A4.

### US-012 — Link a production order to its customer order and SKU

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want each production order linked to its customer order and SKU, so that I can trace a customized product from the customer to PRINTZ and back.

**Acceptance Criteria:**

- A production order shows its GIFTS-4-U order number and SKU, with a link to the customer order.
- A customer order shows all of its production orders.
- Status updates from PRINTZ are attached to the right customer order.

**Traces to:** FR45 (Must)

**Notes / Context:** Event flow A4, C4, D2. Every partner API carries Order.GfuOrderId for this link.

### US-013 — View our active production orders (frontend)

**Role:** PRINTZ

**User Story:** As PRINTZ, I want a list of all active production orders assigned to us, so that I know what is waiting, what is in production and what is late.

**Acceptance Criteria:**

- The list shows every production order that is not yet shipped, with status and estimated completion date.
- Orders whose blanks have not arrived yet are shown as “Awaiting blanks” or something of the sorts (status labels to be discussed).
- I can filter the list by status.

**Traces to:** FR39 (Must, raised – not yet validated)

**Notes / Context:** Event flow A4 (estimate), C4 (blanks received), D2 (in production).

### US-014 — Produce B2B orders first

**Role:** PRINTZ

**User Story:** As PRINTZ, I want B2B production orders placed ahead of B2C orders in my queue, so that business customers are served first.

**Acceptance Criteria:**

- B2B production orders get priority on reserving stock, if they come at the same time as a B2C order.
- Within the same status, B2B orders are listed before B2C orders, then by order date.

**Traces to:** FR48 (Must)

**Notes / Context:** Event flow D2. Uses the account type from US-007.

### US-015 — Receive purchase orders digitally

**Role:** Hong Kong Novelty Goods Inc.

**User Story:** As Hong Kong Novelty Goods Inc., I want to receive purchase orders from GIFTS-4-U through the system, each with SKU, quantity and requested date, so that orders no longer arrive by email.

**Acceptance Criteria:**

- The Control Tower sends the purchase order to the Hong Kong service when the Reorder stock flow starts.
- Each purchase order contains a SKU, a quantity and a requested date, and gets a GIFTS-4-U restock order number.
- If the Hong Kong service cannot be reached, the purchase order is marked “not sent” in the Control Tower and can be resent.

**Traces to:** FR12 (Must)

**Notes / Context:** Event flow B1. Hong Kong API: Order.GfuOrderId, Stock.SKU, Stock.Quantity. Use case Re-Order Stock, E3.

### US-016 — Record and send the status of a purchase order

**Role:** Hong Kong Novelty Goods Inc.

**User Story:** As Hong Kong Novelty Goods Inc., I want to set each purchase order to confirmed, preparing or ready for pickup, so that GIFTS-4-U and DHL always know how far the order is.

**Acceptance Criteria:**

- A purchase order can only have one of the statuses confirmed, preparing or ready for pickup.
- Every status change is sent to the Control Tower and to DHL.
- Every status change is stored with a CET timestamp.

**Traces to:** FR14 (Must)

**Notes / Context:** Event flow B3: “send status updates, delay to control tower, DHL (while preparing the order for DHL)”. Hong Kong API: Order.Status.Label.

### US-017 — See all purchase orders and their statuses in the Hong Kong section

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want the current status of each Hong Kong shipment to be available, so that a shipment that is running late is detected before stock runs out.

**Acceptance Criteria:**

- The Control Tower shows the latest status of each purchase order.
- A purchase order that passes its expected arrival date without being received is flagged “late”.
- A late purchase order is shown on the dashboard and in the Hong Kong section.
- The section reveives its data from the Hong Kong service API.
- Each purchase order shows its number, SKU, quantity, status and expected arrival date.
- I can sort by expected arrival date.

**Traces to:** FR11 (Must)

**Notes / Context:** Event flow B3, B4. Use case Re-Order Stock, E2. Client: supplier statuses are automated (“Shipped”, “In Customs”).


### US-018 — Calculate the expected arrival of a purchase order

**Role:** Hong Kong Novelty Goods Inc.

**User Story:** As Hong Kong Novelty Goods Inc., I want the expected arrival date of each purchase order calculated automatically, so that GIFTS-4-U and DHL get the same date without anyone working it out by hand.

**Acceptance Criteria:**

- Expected arrival = order date + 14 days + 1 day turnaround, plus any delay we report.
- The date is recalculated every time a delay is reported, and the new date is sent to the Control Tower and DHL.
- The date is shown in CET.

**Traces to:** FR32 (Must)

**Notes / Context:** Event flow B2, B3.

### US-019 — Report an exception on a purchase order

**Role:** Hong Kong Novelty Goods Inc.

**User Story:** As Hong Kong Novelty Goods Inc., I want to report an exception on a purchase order, so that GIFTS-4-U knows straight away when we cannot deliver as planned.

**Acceptance Criteria:**

- I can choose the exception type: out of stock, unable to fulfil, or incident (for example a fire).
- I enter a description and the expected delay in days.
- The exception is sent to the Control Tower and DHL.

**Traces to:** FR15 (Must)

**Notes / Context:** Event flow B3, X3. Hong Kong API: Order.Status.Description, Order.Status.Delay. Scenario A: SKU shortage.

### US-020 — See supplier exceptions in the Control Tower

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want supplier exceptions shown on the affected purchase order, so that I know where an order is and what is happening.

**Acceptance Criteria:**

- The Control Tower gets exceptions from the Hong Kong service API.
- The exception type, description, delay and time reported are shown on the purchase order.
- Purchase orders with an open exception are highlighted.

**Traces to:** FR17 (Must)

**Notes / Context:** Event flow B3. Client: “I want to know where that order is and what is happening.”

### US-021 — Send inbound shipment details from Hong Kong to DHL

**Role:** DHL

**User Story:** As DHL, I want to receive the details of each shipment from Hong Kong to the warehouse, so that I can plan the pickup and transport.

**Acceptance Criteria:**

- The details contain the GIFTS-4-U order number, SKUs, dimensions, fragile or non-fragile, route, pickup date and expected delivery date.
- The expected delivery date is 14 days from the pickup date (US-018).
- The shipment is flagged as international.

**Traces to:** FR50 (Must)

**Notes / Context:** Event flow B2. Route: Hong Kong → Warehouse. DHL API: Order.GfuOrderId, Order.Route.

### US-022 — Send blank-item shipment details from the warehouse to DHL

**Role:** DHL

**User Story:** As DHL, I want to receive the details of each shipment from the warehouse to PRINTZ, so that I can pick up the blank items on time.

**Acceptance Criteria:**

- The details contain the GIFTS-4-U order number, SKUs, dimensions, fragile or non-fragile, route, pickup date and expected delivery date.
- Pickup date = order ready date + 1 day turnaround; expected delivery date = pickup date + 1 day transport.
- The details are sent when the Warehouse → PRINTZ flow starts.

**Traces to:** FR50 (Must)

**Notes / Context:** Event flow C1. Route: Warehouse → PRINTZ.

### US-023 — Send customer shipment details from PRINTZ to DHL

**Role:** DHL

**User Story:** As DHL, I want to receive the details of each shipment from PRINTZ to the customer, so that I can collect the finished product and deliver it on time.

**Acceptance Criteria:**

- The details contain the GIFTS-4-U order number, SKUs, dimensions, fragile or non-fragile, route, delivery address, pickup date and expected delivery date.
- expected delivery date = pickup date + 1 day transport.
- The details are sent when PRINTZ marks the order ready for shipment (US-029).

**Traces to:** FR50 (Must)

**Notes / Context:** Event flow D1. Route: PRINTZ → Customer.

### US-024 — Send real-time transport status updates

**Role:** DHL

**User Story:** As DHL, I want to send every status update and delay for an order in transit to GIFTS-4-U and to the party waiting for it, so that everyone knows where the shipment is.

**Acceptance Criteria:**

- Every update is sent to the Control Tower.
- On the Hong Kong → Warehouse route the update also goes to the warehouse; on the Warehouse → PRINTZ route it also goes to PRINTZ.
- Each update has a status label, a description and a CET timestamp, and is stored in the order’s status history. it may also contain a delay in days

**Traces to:** FR51 (Must)

**Notes / Context:** Event flow B4, C3, D3. DHL API: Order.Status (Label, Description, Delay).

### US-025 — Add delays to the expected delivery time

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want the delay an organization estimates for an issue added to the order’s expected delivery time automatically, so that all dates stay current without manual work.

**Acceptance Criteria:**

- New expected delivery = previous expected delivery + organization’s estimated delay.
- The new date is shown in the Control Tower and returned to the webshop the next time it requests the order.
- The old and new dates are both kept in the order’s status history.

**Traces to:** FR55 (Must, raised – not yet validated)

**Notes / Context:** Event flow B4, C3, D3, X1. DHL API: Order.Status.Delay.

### US-026 — Get an alert when an order is delayed

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want an alert in the Control Tower when an order delivery is delayed, so that I know immediately which orders will arrive late.

**Acceptance Criteria:**

- The alert appears on the dashboard and in the organization's section as soon as organization reports a delay.
- The alert shows the order number, owner, status, type (B2B or B2C) description and estimated delay.
- B2B orders also trigger an email, containing the same information.

**Traces to:** FR3 (Must)

**Notes / Context:** Event flow B4, C3, D3. The task created for the same delay is US-027.

### US-027 — Get a new task when an order is delayed

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want a new task in the Control Tower when an order delivery is delayed, so that I can keep track of the organizations I need to contact and issues I need to reseolve.

**Acceptance Criteria:**

- The task goes to the task list as soon as organization reports a delay.
- The task shows the order number, owner, status, description and maybe next step.

**Traces to:** FR3 (Must)

**Notes / Context:** Event flow B4, C3, D3. The alert raised for the same delay is US-026.


### US-028 — See orders in transit

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want a section listing all orders currently in transit with DHL, so that I can see what is on the road on every route.

**Acceptance Criteria:**

- The section lists shipments on all three routes: Hong Kong → Warehouse, Warehouse → PRINTZ and PRINTZ → Customer.
- Each shipment shows its order number, route, latest DHL status, expected delivery date and international flag.
- The list updates when DHL sends an update.

**Traces to:** FR53 (Must)

**Notes / Context:** Event flow B4, C3, D3.

### US-029 — Update the production status of an order

**Role:** PRINTZ

**User Story:** As PRINTZ, I want to set the production status of an order to Pending, In Production, Ready for Pickup or Delayed, so that GIFTS-4-U and DHL know where the order is.

**Acceptance Criteria:**

- I can only choose one of the four statuses.
- Every status change is sent to the Control Tower and to DHL.
- Every status change is stored with a CET timestamp.

**Traces to:** FR36 (Must)

**Notes / Context:** Event flow D2: “send status updates to control tower, DHL (while preparing the order for customer)”. PRINTZ API: Order.Status.

### US-030 — Record the estimated completion date

**Role:** PRINTZ

**User Story:** As PRINTZ, I want to enter an estimated completion date for each production order, so that GIFTS-4-U can give customers a reliable delivery date.

**Acceptance Criteria:**

- Each production order has an estimated completion date.
- At first the date is an estimate based on the order (A4); after the blanks are picked up by DHL, PRINTZ will receive an update.
- Changing the date sends it to the Control Tower, which recalculates the customer’s delivery date.

**Traces to:** FR40 (Must)

**Notes / Context:** Event flow A4, D2.

### US-031 — See sales trends per product (frontend)

**Role:** GIFTS-4-U CEO

**User Story:** As a GIFTS-4-U CEO, I want to see sales trends per product, so that I can plan purchasing and set sensible re-order thresholds.

**Acceptance Criteria:**

- Statistics are calculated automatically from recent orders.
- I can see units sold per product per week and per month.
- I can choose the period shown (last 4 weeks, last 3 months, last 12 months).

**Traces to:** FR9 (Must)

**Notes / Context:** Uses the stock changes sent in A5 and B5. Not a step in the event flow itself.

### US-032 — Identify dead stock (frontend)

**Role:** GIFTS-4-U CEO

**User Story:** As a GIFTS-4-U CEO, I want a list of products that have not sold within a set period, so that I can stop re-ordering items that only take up warehouse space.

**Acceptance Criteria:**

- The list shows SKU, product name, quantity in stock and date of last sale.
- I can set the period that counts as dead stock (for example 90 days).
- The list is sorted by quantity in stock, highest first.

**Traces to:** FR9 (Must)

**Notes / Context:** Not a step in the event flow itself. The default dead-stock period is not in the requirements; confirm with the client.

---

## Part 2 — Extra stories for event-flow steps without a Must-have FR

These steps are in the event flow but no Must-have FR covers them. Where a Should-have FR is related, it is named in Notes / Context.

### US-033 — Send order details to the warehouse

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want every new webshop order sent to the warehouse automatically, so that the warehouse can reserve the blank items and prepare them without re-typing the order.

**Acceptance Criteria:**

- The warehouse receives the order number, SKUs and quantities as soon as the order is placed.
- The ordered quantities are reserved, so available stock = stock in the warehouse − reserved stock.
- The same items cannot be reserved for two orders.

**Traces to:** Event flow A2 (no Must-have FR)

**Notes / Context:** Related: FR8 (Should). Use case Order Custom Product, step 8.

### US-034 — Send stock changes to the Control Tower

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want the warehouse to send every stock change to the Control Tower, so that the stock shown in the Control Tower and the webshop is always current.

**Acceptance Criteria:**

- A stock change is sent for every reservation, shipment out, and reception of a purchase order.
- Each change contains SKU, old quantity, new quantity, reason and a CET timestamp.
- The Control Tower checks each change against the product’s threshold (US-001).

**Traces to:** Event flow A5, B5 (no Must-have FR)

**Notes / Context:** Related: FR8 (Should). Warehouse API: Stock.SKU, Stock.Quantity, Stock.Threshold.

### US-035 — Start the right flow after a stock change

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want the Control Tower to decide after each stock change whether stock must be re-ordered or the order can go to PRINTZ, so that every order moves to its next step without me deciding by hand.

**Acceptance Criteria:**

- If there is enough stock for the order, the Warehouse → PRINTZ flow starts.
- If stock falls to or below the threshold, the Reorder stock flow starts and a purchase order is sent to Hong Kong (US-015).
- If both apply, the order still goes to PRINTZ and a purchase order is created as well.

**Traces to:** Event flow A6 (no Must-have FR)

**Notes / Context:** Related: FR7 (Should). The re-order quantity rule is not defined in the requirements; confirm with the client.

### US-036 — Get a task when stock crosses the threshold

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want a task created automatically when a stock change takes a product to or below its threshold, so that I can check that re-ordering is under way.

**Acceptance Criteria:**

- A task is created only when the change crosses the threshold (from above to at or below), not for every change below it.
- The task shows the SKU, the new quantity, the threshold and the linked purchase order.
- Only one open restock task exists per SKU at a time.

**Traces to:** Event flow X2 (no Must-have FR)

**Notes / Context:** Related: FR5 (Should). Control Tower API: Order.Task (Description, Action).

### US-037 — Confirm reception of a purchase order at the warehouse

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff working in the warehouse, I want to process the arrived stock order, so that the Control Tower know the delivery is done and waiting orders can continue.

**Acceptance Criteria:**

- Confirming reception sends a “received” update to the Control Tower.
- The full ordered quantity is added to stock and sent as a stock change (US-034).
- Orders that were waiting for this stock start the Warehouse → PRINTZ flow.

**Traces to:** Event flow B6, B7 (no Must-have FR)

**Notes / Context:** Related: FR8 (Should). Use case Re-Order Stock, B8.

### US-038 — Send preparation updates from the warehouse

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff working in the warehouse, I want to send status updates while I prepare blank items for PRINTZ, so that the Control Tower and DHL know when the shipment will be ready.

**Acceptance Criteria:**

- I can set the statuses Picking, Packed and Ready for pickup.
- Each update is sent to the Control Tower and DHL.
- A delay entered here is added to the order’s expected delivery date.

**Traces to:** Event flow C2 (no Must-have FR)

**Notes / Context:** Warehouse API: Order.Status (Label, Description, Delay). The status labels are a proposal; confirm with the team.

### US-039 — Know when blank items are on their way to PRINTZ

**Role:** PRINTZ

**User Story:** As PRINTZ, I want to receive DHL’s status updates and delays for blank items coming from the warehouse, so that I can plan production around their arrival.

**Acceptance Criteria:**

- Each incoming shipment shows its linked production order, latest DHL status and expected delivery date.
- A delay from DHL updates the expected delivery date and is shown on the production order.

**Traces to:** Event flow C3 (no Must-have FR)

**Notes / Context:** The Control Tower side of C3 is covered by FR51 (US-024).

### US-040 — Confirm reception of blank items at PRINTZ

**Role:** PRINTZ

**User Story:** As PRINTZ, I want to confirm that blank items arrived, so that the Control Tower know the delivery is done and production can start.

**Acceptance Criteria:**

- Confirming reception sends a “received” update to DHL and the Control Tower.
- The production order changes from “Awaiting blanks” to Pending.
- From this moment PRINTZ is the current owner of the order in the Control Tower.

**Traces to:** Event flow C4, C5 (no Must-have FR)

### US-041 — Keep track of who owns an order

**Role:** GIFTS-4-U Staff

**User Story:** As GIFTS-4-U Staff, I want the Control Tower to track the current owner of each order, so that I know who is responsible for the next update.

**Acceptance Criteria:**

- The owner changes with the flow: Warehouse → DHL → PRINTZ → DHL → Customer; for re-orders: Hong Kong → DHL → Warehouse.
- Only updates from the current owner change the order’s status; earlier estimates (such as PRINTZ’s first estimate) are replaced by them.
- Each owner change is stored in the order’s status history.

**Traces to:** Event flow A4 note (“all updates will come from the current owner”) (no Must-have FR)

**Notes / Context:** Control Tower API: Order.CurrentOwner.

### US-042 — Get the latest order status from the Control Tower

**Role:** Customer (Business & Individual)

**User Story:** As a Customer (Business & Individual), I want “My Orders” to show the latest status of my order, so that I always know where my order is.

**Acceptance Criteria:**

- When I open “My Orders” or an order’s details, the webshop requests the latest status, delays and expected delivery date from the Control Tower.
- The Control Tower does not push updates to the webshop; it answers the webshop’s requests with its current data.
- “My Orders” shows the latest status, its time in CET and the current expected delivery date.
- Updates on purchase orders (Hong Kong) are only shown as a delay on the customer orders they affect, not as separate statuses.

**Traces to:** Event flow X1 (no Must-have FR)

**Notes / Context:** FR20 (Must) covers the delivery date only (US-008); this story covers the status itself. Control Tower API: Order.Status, Order.EstimatedDeliveryTime.

---

## Part 3 — Coverage

### Must-have FR → stories

| FR | Stories |
|----|---------|
| FR2 | US-009 |
| FR3 | US-026, US-027 |
| FR6 | US-001 |
| FR9 | US-031, US-032 |
| FR11 | US-017 |
| FR12 | US-015 |
| FR13 | US-017 |
| FR14 | US-016 |
| FR15 | US-019 |
| FR17 | US-020 |
| FR19 | US-004 |
| FR20 | US-008 |
| FR22 | US-007 |
| FR23 | US-003 |
| FR24 | US-002 |
| FR27 | US-006 |
| FR32 | US-018 |
| FR34 | US-010 |
| FR35 | US-011 |
| FR36 | US-029 |
| FR37 | US-029 |
| FR38 | US-029, US-026 |
| FR39 | US-013 |
| FR40 | US-030 |
| FR45 | US-012 |
| FR46 | US-029 |
| FR48 | US-014 |
| FR50 | US-021, US-022, US-023 |
| FR51 | US-024 |
| FR53 | US-028 |
| FR55 | US-025 |
| FR57 | US-005 |

### Event-flow step → stories

| Step | Description | Stories |
|------|-------------|---------|
| A1 | Webshop requests SKU quantity from warehouse | US-002, US-003 |
| A2 | Order details → warehouse | US-033, US-004, US-005, US-006 |
| A3 | Order details → Control Tower | US-009, US-007 |
| A4 | Order details → PRINTZ (estimate first) | US-010, US-011, US-012, US-013, US-030, US-041 |
| A5 | Warehouse stock changes → Control Tower | US-034 |
| A6 | Trigger Reorder or Warehouse → PRINTZ | US-035, US-001 |
| B1 | Control Tower → Hong Kong | US-015, US-017 |
| B2 | Hong Kong → DHL (details, 14-day delivery) | US-021, US-018 |
| B3 | Hong Kong status updates and delays → Control Tower, DHL | US-016, US-017, US-019, US-020 |
| B4 | DHL updates and delays → warehouse, Control Tower | US-024, US-025, US-026, US-027, US-028 |
| B5 | Warehouse stock changes → Control Tower | US-034, US-037 |
| B6 | Warehouse reception update → DHL, Control Tower | US-037 |
| B7 | Trigger Warehouse → PRINTZ | US-037, US-035 |
| C1 | Warehouse → DHL (details, 1 + 1 day) | US-022 |
| C2 | Warehouse preparation updates → Control Tower, DHL | US-038 |
| C3 | DHL updates and delays → Control Tower, PRINTZ | US-024, US-025, US-026, US-027, US-028, US-039 |
| C4 | PRINTZ reception update → DHL, Control Tower | US-040, US-012 |
| C5 | Trigger PRINTZ → customer | US-040 |
| D1 | PRINTZ → DHL (details, 1 + 1 day) | US-023, US-029 |
| D2 | PRINTZ status updates → Control Tower, DHL | US-029, US-030, US-014 |
| D3 | DHL updates and delays → Control Tower | US-024, US-025, US-026, US-027, US-028 |
| X1 | Webshop pulls status updates and delays from the Control Tower | US-042, US-008, US-025 |
| X2 | Threshold crossed → task | US-036, US-001 |
| X3 | Delay update → task | US-027, US-019 |

### Open points found while writing

- **Delivery time placement:** FR23 asks for a delivery time per product in the webshop; the stories show it only on the order creation page, calculated from the ordered quantity. FR23 should be reworded. See US-003.
- **Hong Kong lead time:** the event flow says 14 days from order; FR32 says 2 weeks’ transport + 1 day. See US-018.
- **Pre-made products:** the event flow has no warehouse → customer route for pre-made products (FR57). See US-005.
- **Re-order quantity:** neither the requirements nor the event flow say how many units to re-order. See US-035.
- **Warehouse preparation statuses:** the labels in US-038 are a proposal.
