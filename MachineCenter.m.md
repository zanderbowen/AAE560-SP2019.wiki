# Owner
Jarod

# Properties
* _Operational group - this should match the Activity lettering in the Work Order routing. Machine Centers in operational group A perform A activities. (Haven't added this part yet)_
* machines_running - a vector of 1s and 0s that say which machines are running
* _Overtime - a flag set by the supervisor that lets the machine know that it can work overtime to make up schedule (Haven't added this part yet)_
* _Current Job - information from the work order passed into the machine center object from a Supervisor object (work order number, start time, end date, vendor supplied hardware required, vendor supplied material delivered to job shop)_
* job_status - true or false depending on whether the job is finished
* machine_hours - a vector that keeps track of the hours of each machine.
* max_machine_hours - value that the supervisor can set that limits the hours each machine can run.
* warning_flag - lets the supervisor know that know machines are working

# Methods
* Check to ensure the vendor parts have been delivered
* Find vendor parts/ ask about other work
* Perform work
* Inform supervisor that work is complete and provide hours worked
* Determine if the machine can be run based on time (e.g. working hours or overtime hours) - only work if the machine is scheduled to perform work