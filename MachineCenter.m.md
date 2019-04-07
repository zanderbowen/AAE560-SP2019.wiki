# Owner
Jarod

# Properties
* Operational group - this should match the Activity lettering in the Work Order routing. Machine Centers in operational group A perform A activities.
* Machine number - A unique identifier for each machine in an operational group.
* Overtime - a flag set by the supervisor that lets the machine know that it can work overtime to make up schedule
* Current Job - information from the work order passed into the machine center object from a Supervisor object (work order number, start time, end date, vendor supplied hardware required, vendor supplied material delivered to job shop)
* Next Job - information from the work order passed into the machine center object from a Supervisor
* Job Complete
* Hours worked

# Methods
* Check to ensure the vendor parts have been delivered
* Find vendor parts/ ask about other work
* Perform work
* Inform supervisor that work is complete and provide hours worked
* Determine if the machine can be run based on time (e.g. working hours or overtime hours) - only work if the machine is scheduled to perform work