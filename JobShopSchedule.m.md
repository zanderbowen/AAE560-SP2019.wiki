# Owner
Zander

I see the main point of this class as essentially holding all the work scheduled for the job shop. If this were to be graphed, it would look like a Gantt chart for all the work in the Job Shop.

I see a property that is most likely 3-D array or similar that holds this information. Not every element in the array will be full, so care will need to be taken with its initialization. It is possible that a [Structure](https://www.mathworks.com/help/matlab/ref/struct.html) or [Cell Array](https://www.mathworks.com/help/matlab/cell-arrays.html) data type may better than just a strict array. I see the depth of the array as being each "Machine Center" (i.e. each alpha level entity) in the job shop and the rows being the Work Order/Operation to be worked and columns being the hours that the work is planned for.

There will need to be a method that searches the WorkOrder array and extracts the operations from the routing. The routing link weights are the durations. Using due date and the routing network, the start dates and finish dates for each operation can be calculated.

Each entry into the array should also identify the WorkOrder number that it came from, which is the index of the WorkOrder in the array of WorkOrder objects.

In evolution #1, the following classes should only be able to read the schedule:
* Director
* Supervisor
* Vendor (to know when to deliver the part)

# Future Work
A cool feature would be to show a Gantt chart that has planned work bars and then a status bar underneath that updates real time with the model. Kind of like the progress bar one would see in the Tracking Gantt in Microsoft Project.