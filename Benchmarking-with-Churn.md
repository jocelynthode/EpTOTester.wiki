# Synthetic Churn
We should run 3 scenarios:

* Kill one peer per minute (Don't kill the coordinator)
  * Use docker kill
* Kill one peer per minute (Kill the sequencer for JGroups)
  * [ ] How should we find the coordinator easily ? (First member of JGroups view?)
* Kill one peer + Add one peer every 2 minutes
  * [ ] A problem to fix, how to add a peer (with a new IP preferably)
  * [ ] Docker service update randomly kills other services
  * [ ] We can't select a swarm overlay when not a service (maybe two services one adding, one removing)

# Real Churn
Take a look at FTA