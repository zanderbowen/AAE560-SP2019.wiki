# Owner
Anna

# Properties
* part_delivered - variable that only the Vendor class is able to read/write to telling receiving that they delivered a part for a specific work order and operation

# Methods
* Check to see if a part(s) have been delivered
* If parts have been delivered, mark them as delivered in the appropriate place in routing and activity
* After parts have been delivered, clear the part_delivered property