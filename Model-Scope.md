As I have spent more time thinking about the model I have had some thoughts on scope, which I am writing down here to discuss and keep track of. I think scope management is going to be really important, I am looking at the amount of work ahead and it seems like a lot. This is an attempt to start the de-scoping effort early rather than in the few days before the due date.

# Research Question
Ultimately, this project will investigate modifying the job shop feedback communication network with respect to its topology and protocols and its effect on job shop performance as measured by cost and schedule variance. From a System-of-Systems perspective, we ask the question of whether the application of elements of collaborative control theory offer improved metrics to the job-shop and how it impacts the member constituents at the SoS delta level?

# Hypothesis
We hypothesize that job shop cost and schedule variance will be improved overall by increasing averaged clustering coefficients in the command and control network and increasing betweenness centrality at the alpha level entities.

# Core
* Generate a model that is sufficient enough to test our hypothesis and answer our research question.
* Customer goodwill due to on time delivery is becoming much more important in my mind (impact of member constituents from research question). Obviously the business needs to ensure it is profitable but from my own experience, there is an intangible in having a supplier deliver on time and is worth a little extra cost for that peace of mind. To manage goodwill, than I think it is worthwhile to run negative negative schedule variance, especially if there is some management reserve built into the estimate to cover issues.
* 

# Topics of Discussion
* Do we need to have parallel path routing? This would save some coding and verification complexity.
* Can the Director "no quote" a WO due to lack of resources?
* The use of overtime to meet delivery dates. In my mind, this is the knob to turn to maintain customer goodwill.
* We need to perform some literature research on customer goodwill.
* Time is the penalty paid for a poor communication network. We use the network I proposed earlier, as the basis, and for each link traversed with a question and returned with an answer penalizes work one hour.
* To eliminate the resource leveling problem, can we just model the shop by pushing one work order through at a time? This coupled with serial operations could significantly reduce the model complexity.

# Not in Scope
* Schedule optimization program. I think we should stick with a simple scheduling process that can be repeated to test various topologies. While not most efficient I don't think that it is important in testing our hypothesis. If we run the same simulation on two different topologies than I think we are testing the hypothesis while not taking on more scope than we can handle. **I think improving schedule and cost variances are more likely to be due to schedule optimization algorithms than anything else. We may some return for a better communication network, but I am starting to doubt that idea the more I think about it.**
* Let's not worry about cost of vendor supplied parts to reduce complexity.
* Adding additional work capacity to meet higher demand. Assume that the director will just turn away the work to maintain model simplicity.