[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/B9VT7ioj)

## Current issues

- ~~Shorter shipment number so that we dont have to write a long shipment id in the edit inspection log, maybe it should not be a requirement to write in the shipment id.~~ DONE: IDs are now 8 characters, and edit windows for warehouse, inspections and travel log are auto-filled in with the original data so you only need to change what you want to change.

* ~~All decimals instead of commas for numbers~~ DONE: Through setting the Locale for the whole program.

- ~~Highlight cell red if approaching 14 day max.~~

- ~~(Error thingy in status when doing handle action) NOTE: With the new test data method I can not reproduce the error, it was probably fixed by sorting the travel log lists. Close issue or investigate further? ~~

- ~~More info button with window showing full addresses for Warehouses~~

- ~~edit Shipment button & window, cells not editable~~

# Purpose

## Keeping track of warehouse inventories, optimizing inventory management and warehouse space. Needs detailed information about 
- ~~warehouse capacity. TODO: add information about remaining capacity in warehouses.~~
- ~~current stock levels~~
- ~~incoming and outgoing shipments~~

# To implement

### Business Description
1. ~~warehouse capacity (model)~~
2. ~~current stock level (model)~~
3. ~~incoming/outgoing shipments (model)~~

### Additional descriptions and business rules
4. ~~unique warehouse names (model)~~
5. ~~unique warehouse names (controller input error check)~~
6. ~~regions north, south, central (model)~~
7. ~~warehouse information: address (model)~~
8. ~~warehouse information: capacity (model)~~
9. ~~last inspection date (model)~~
10. ~~warehouse info: shipments (model)~~
11. ~~warehouse info: shipment status (model)~~
12. ~~shipment info: has been inspected (model)~~
13. ~~shipment info: last inspection date (model)~~
14. ~~shipment info: inspection(s) info (model)~~
15. ~~shipment info: log of locations and dates (model)~~

### System requirements
16. ~~Written in the programming language Java(tm) (model)~~
17. ~~MVC (model + view + controller)~~
18. ~~Github~~
19. ~~Naming conventions~~

### Functional requirements
20. ~~warehouse info: create (controller) TODO: fix capacity setting right, disregards input and sets it to 50000 now.~~
21. warehouse info: read (controller) TODO: use full address
22. ~~warehouse info: update (controller) TODO: inspection date disappears when clicked (!?)~~
23. ~~warehouse info: delete (controller)~~
24. ~~shipment info: create (controller) TODO: make shipments tableview update~~ 
25. ~~shipment info: read (controller)~~
26. ~~shipment info: update (controller) TODO: editing volume needs dot, not comma, for decimals.~~
27. ~~shipment info: delete (controller)~~
28. ~~shipment log info: create (controller)~~
29. ~~shipment log info: read (controller)~~
30. ~~shipment log info: update (controller) TODO: update timestamps?~~
31. ~~shipment log info: delete (controller) TODO: should this be possible?~~
32. ~~inspection info: create (controller)~~
33. ~~inspection info: read (controller)~~
34. ~~inspection info: update (controller) TODO: new edit window( both in shipment and warehouse)~~
35. ~~inspection info: delete (controller) TODO: Delete button (both in shipment and warehouse)~~
36. ~~display info on all shipments for a warehouse (controller)~~
37. ~~display info on a shipments previous warehouses (controller)~~
38. ~~display entire inspection log for a shipment~~
39. ~~add inspection entries for a shipment~~
40. ~~remove inspection entries for a shipment TODO: delete button~~
41. ~~add shipment logs for a shipment~~
42. ~~remove shipment logs for a shipment TODO: what does that mean for continuity?~~

### System restrictions
43. ~~Warehouse capacity cannot be negative TODO: error hantering i tableview editing~~

44. - Further work after the above is finished.