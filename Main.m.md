# Owner
Matt

# Timing

The biggest feature of the Main.m is the implementation of a synchronous timer.

The purpose of this feature is to provide the construct of time and discrete points in time where methods in the classes will be executed. I see this as being similar to the way the [timer](https://www.mathworks.com/help/matlab/matlab_prog/timer-callback-functions.html) was implemented in the BOIDS code. I know some of you looked at that code and hopefully that aspect stood out. It did to me :)

My assumption is that each time period will be equivalent to one job shop hour.

Rather than using dates, I think we should just use hours for all timing operations. This would include due dates for products as well as the job shop schedule.

# Object Instantiation and Arrays/Vectors
Main will also instantiate all the objects from the classes that we create.
I see the following object arrays (i.e. a need for more than one object)
* Work orders - Note: The unique identifier for each Work Order shall be the index of the work order in the Work Order array. ProofConcept.m calls this array job_shop_work_orders.
* Supervisors - Each machine center (i.e. a grouping of machines that perform the same function) has a supervisor.
* Machines - Each machine center will have a vector of the machines that comprise it.

# Model Execution
Main will call class methods to "animate" the model.