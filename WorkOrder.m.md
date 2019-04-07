# Overview

A Customer object instantiates a Work Order object as a proxy for a Purchase Order to Sales Order to Work Order process.

Once the Director object see that a new Work Order object has been generated it then adds the WorkOrder operations and routing as [directed graph](https://www.mathworks.com/help/matlab/ref/digraph.html). For simplicity, the directed graph object will be stored as the property routing in WorkOrder object.

This is called routing because it holds the operations and their sequence.

# Properties
* Status (new, planned, in work, closed, cancelled)

Per the ProofConcept.m, the directed graph object can be accessed as follows:
job_shop_work_orders(1).routing.Edges

![Edges Table](https://i.imgur.com/gk6JGGb.png)

## job_shop_work_orders().routing.Edges will contain the following information
* EndNodes - the edge/link source and target node indices automatically created by MATLAB
* Weight - edge/link weight automatically created by MATLAB
* Operation/Activity - custom added data by director that is the name for the edge/link - I propose that this also correspond to the name of the Machine Center Group performing the work. If there are multiple machines than A.1 or something similar would be assigned to perform the work.
* VendorPart - custom added boolean data used to indicate if an outside vendor must supply a part before the work can start
* PartDelivered - custom added boolean data used to indicate if the part was delivered
* WorkComplete - custom added boolean data used to indicate that a specific Operation/Activity has been completed.
* HoursWorked - custom data to track the hours worked on each operation, required to calculate schedule variance
* BudgetedCost - custom data to track the budgeted cost for vendor supplied parts, required to calculate cost variance
* ActualCost - custom data to track the actual cost of vendor supplied parts, required to calculate cost variance
* CV - custom data to hold cost variance per operation
* SV - custom data to hold schedule variance per operation

Note: The above properties are individually accessible as follows (e.g. link weight): job_shop_work_orders(1).routing.Edges.Weight

# Methods
* Calculate CV and SV
* Calculate total CV and SV

# Accessibility
For Evolution #1 the WorkOrder properties should only be accessible to:
* Director
* Receiving
* Vendor
* Supervisor