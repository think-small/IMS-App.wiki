This section provides a common, ubiquitous language to ensure clear communication among developers and stakeholders. Additionally, a high level overview can be found by examining the breakdown of the problem and solution space.

## Ubiquitous Language
* There are multiple departments within in the lab.
* Each department has multiple items that it needs.
* Some items may be used by multiple departments (ie transfer pipettes)
* Most items have a lot number.
* Most items have an expiration date.
* Users scan QR codes when taking an item off the shelf.
* Users periodically receive new shipments of items (known as a 'standing order').
* Users receive urgent shipments of items when critical inventory levels are reached.
* Users unload items from shipments by placing items in the correct spots within the lab.
* Users must check if items have a new lot number prior to placing them in inventory.
* If an item is a new lot, users must place all new lot items in a bucket and include a 'red card' indicating that a new lot workup is required before use.
* Users periodically check inventory levels to ensure no items are reaching critical levels

## Subdomains
### Inventory Management
* Configure metadata for each item.
* Generate automated notifications.
* Handle users scanning QR codes when taking items off the shelf.
* Handle updates whenever new shipments of items are received in the lab.
* Handle configuration of notifications (resolve & hide from view, modify email list per department)

### Projection Generation
* Contains the current state of the system. Current state that is tracked includes:
    * Current item quantity
    * Unresolved notifications

## Bounded Contexts
### InventoryManagement
* Aggregates
    * Department
* Entities
    * Item
    * Notification
* Domain Events
    * ItemBarcodeScanned
* Integration Events
    * Publish
        * ItemReceived
        * ItemUsed
        * ItemQuantityAdjusted
    * Consume (None)

### ProjectionService
* DDD isn't suitable for this service as its merely dealing with creating data sets to be consumed by the frontend.
* Projection object models include:
    * ItemQuantityProjection
    * ItemNotificationProjection
 * Integration Events
    * Publish (None)
    * Consume
        * ItemReceived
        * ItemUsed
        * ItemQuantityAdjusted