# SoS Entity Interactions

## Customer - Director
* Typically customer and job shop negotiate a due date.
* In this model, customer proposes a due date, director unilaterally determines the actual due date based on the full scope of work in the shop.
* Typically, the customer is not given a heads up that part will be late. Less goodwill could be lost if the job shop gave the customer a heads up that an order was going to be late. This would allow for the customer to try to mitigate the lateness of the component.

## Director - Supervisor - Machine
* Director determines routing and performs a backwards pass thru routing to determine operation due dates.
* As the job shop as a whole starts to "slip" the Director should be pushing new work due dates to the right give the shop breathing room to get back to meeting customer dates.
* Supervisor is responsible for hitting operation due dates by juggling the machine's it is responsible for.
* Director and Supervisor have the ability to "turn-on" overtime (emergent behavior) for a machine to attempt to hit a work order due date. The risk is when should this be done? Too early and the management reserve is blown and too late and the date is missed. Outsourcing is another knob that can be turned to potentially improve on time delivery to the customer. However, this may make our model too complex.
* Communication required to make decisions is paid as a time penalty with respect to the communication network. Total distance in communication times two is the time penalty paid for communication to gain an answer or information. Link weights should likely increase as communication moves from alpha to beta to gamma levels.
* Machine's don't typically give their supervisor or director a heads up that they will be late. ERP systems can bridge this gap, but most job shops are not that technologically advanced. This model could be used to sell job shops on the value of investing to improving their ERP technology (i.e. improvement of the feedback loop of the control system).

## Machine - Receiving
* Machine typically doesn't know a vendor part is not delivered until it goes to perform the work.
* Status quo for determining where a vendor part is located is communication is routed from machine to supervisor to receiving to vendor. There are different network topologies to experiment with here to improve this communication.

## Receiving - Vendor
* Vendors don't typically give advance notice to the job shop that parts will be late. An improved communication protocol would be to give receiving a heads up that parts will be late so that communication to locate parts can be avoided and a different job can be worked.
* Here is where having stocked parts can be useful (emergent behavior) it allows productive work to be performed while waiting on a vendor to deliver parts. I think we will want the vendors on average to delivery parts 10%??? earlier than they are needed.