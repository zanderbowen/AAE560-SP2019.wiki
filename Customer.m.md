# Owner
@mchrisler

# Properties
* Goodwill - later this goodwill factor will manipulate the stochastic release of orders to the job shop, decreasing goodwill will equal a slower order rate

# Methods
* Instantiate work order - abstraction of a whole long list of orders that are typically created, this should include a due date (the director has to agree to this due date, modify it, or close this work order)
* Calculate goodwill towards job shop - based on delivery date and bad goodwill from a missed delivery date can be offset by good communication from the job shop. Goodwill between 80 and 100% on time delivery is satisfactory, less than 80 to 50% is acceptable, less than 50% is do not use this shop.

# Accessibility
* Customer objects