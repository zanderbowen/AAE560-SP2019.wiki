A Customer object instantiates a Work Order object as a proxy for a Purchase Order to Sales Order to Work Order process.

Once the Director object see that a new Work Order object has been generated it then adds the WorkOrder operations and operations as [directed graph](https://www.mathworks.com/help/matlab/ref/digraph.html). For simplicity, the directed graph object will be stored as the property routing in WorkOrder object.

This is called routing because it holds the operations and their sequence.

Per the ProofConcept.m, the directed graph object can be accessed as follows:
job_shop_work_orders(1).routing.Edges

For Evolution #1 the WorkOrder properties should only be accessible to:
* Director
* Receiving