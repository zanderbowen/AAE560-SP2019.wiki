# Owner
Zander

# Properties
* Operational group - this should match the Activity lettering in the Work Order routing. Supervisor A manages machines in operational group A that perform A Activities.

# Methods
* Organize Machine Center operations so that each machine is assigned work. Tweak the JobShopSchedule object as necessary to assign work to individual machines.
* Pass necessary information from specific WorkOrder object to the individual machine performing the work. E.g. VendorPart and PartDelivered.
* Mark work complete on the WorkOrder object so that next Supervisor knows that one of his machines can start work. Also record time worked on the specific operation.