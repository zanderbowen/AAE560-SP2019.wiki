# Owner
Jarod

# Properties
* delivery_time (It creates a variable to hold the due date value for the part from the Work Order)
* part_delivered (flag of 0 or 1 that notifies everyone whether or not that part has been delivered)
* waiting_to_send (internal flag that says order was received)
* early_delivery - The percent early delivery that the job shop prefers from its vendors. Maybe the director can set this???

# Methods
* checkWorkOrder (Read Work orders to determine if a vendor supplied part is required)
* sendVendorPart (wait for the global time to equal delivery time*(1-early_delivery) then send the part and reset the flags as well as setting part_delivered to 1 so that others will know that its sent to receiving.