# Description
This page will host feedback notes from the bi-weekly demonstrations of our prototypes to our stakeholders

## 2026-11-30
### Critiques on the Application
* You need to properly separate the Control Tower(, Warehouse), DHL, Webshop, Customer, Hong Kong Novelty Goods Inc. and PRINTZ frontends visually.
    * Get the different logos for the organizations in the frontends, as this will help differentiate between DHL and GIFTS-4-U for example
    * Use different color themes to differentiate between frontends (also related to branding, for example DHL uses predominantly red, yellow, black and white frequently)
    * Needless to say, this also means to separate the backends out: separate servers, webservers, microservices, etc.
    * Mike’s critique (verbatim): "Where the hell are we? It looked like the demo is all part of the control tower even though it isn’t -- we're clearly looking at different views."
    * Mike’s critique (verbatim): "Are we in DHL? Aren’t we in DHL?"
    * Mike’s critique (verbatim): "Get a brand logo on there -- 'hey, now we can see it’s DHL; Hey, now we can see it’s GIFTS-4-U'"
* Make sure to respect and use Nielsen’s Heuristics in the frontend
    * I anticipate that Mike is going to ask us questions about our UXD so we should be able to defend our UXD choices and cite a handful of Nielsen's Heuristics when doing so

### Critiques on the Prototype itself
* Mike's critique (verbatim): "How do we know what the scenario is while the scenario is running? It’s nice to simulate a situation, but it’s difficult for Fiona to see what the scenario is since she’ll have to remember the scenario description."
* Mike's critique (verbatim): "The screen where you can see the different scenarios is titled “Control Tower” even though it isn’t. The demo should’ve started with “this is our demo, here are six scenarios, click on the “Start” button to get taken through a scenario."
* Notification positions are inconsistent – some of the are in the top and the bottom.

### Requested Edits/Additions to our Requirements
* DHL uses three standard sizes for boxes: S, M and L. A DHL Order will have this information. It should be in there, but keep it as simple as possible.
* CEO (Fiona) wants to be able to contact each customer directly – via email and phone 
    * It seems our design already includes this but let's make sure we implement it too
* International DHL and Dutch DHL MUST be separated out. Staff will contact the international DHL for overseas shipping problems, whereas staff will contact the Dutch DHL for domestic shipping problems
    * Mike's critique (verbatim): "In DHL, I have to ring someone differently if there are problems internationally or if there are problems within the Netherlands"
* We most likely already have this, but I will mention it anyway since Mike emphasized it: EACH ORGANIZATION NEEDS ITS OWN ORDER NUMBER FOR A PARTICULAR ORDER. If GIFTS-4-U sends 5 custom coffee cups to someone, then each organization will have its own order number that they assign to this order that they will use to refer to the same order.
    * GIFTS-4-U Webshop might have an order number like "G4U23943851829" that they use to refer to the order
    * DHL might have an order number like "DHL1232S384890S" that they use to refer to the order when shipping it from GIFTS-4-U to PRINTZ
    * PRINTZ might have an order number like "PRZ8738545312848" that they use to refer to the the order
    * DHL might have an order number like "DHL26692647482S" that they use to refer to the order when shipping it from PRINTZ to the Customer (or back to the GIFTS-4-U Warehouse)

### Compliments (we know they'll like it if we keep/implement this)
* CEO (Fiona) enjoyed the colors in our six prototype scenarios