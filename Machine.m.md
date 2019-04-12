# Properties
* functional_class                                  %property that assigns the machine to a specific class and therefore a supervisor
* machine_idle                                      %flag that says the machine is available for work but not working
* machine_running                                   %flag that says whether the machine is running
* machine_hours                                     %total hours worked
* max_machine_hours                                 %maximum hours allowed by the supervisor
* waiting_on_part                                   %waiting for part from vendor
* job_status                                        %lets the supervisor know that the job is finished
* work_needed                                       %variable set by the Supervisor of how many hours for this machine to work

# Methods
* Function doWork: nested if statements to make sure that this machine can work, if it can it works for an hour and records it. _Checks vendor part(not added yet)_, Checks whether the machine can work based on max_hours, Checks to see if it has the go ahead from the Supervisor(X) of its functional class (X). If it can work but its not currently working then it flags itself as machine_idle. If it thinks that its job is done then it flags its job_status as true to signify complete. (there is a matching variable check in Supervisor class)