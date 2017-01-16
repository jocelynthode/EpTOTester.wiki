# Goal
We want to modify the `run_benchmarks.py` and `churn.py` so that they can be used with virtually any application needed to be deployed

# Framework Goals
* Application Configuration through YAML files
* Integrated dstat to measure traffic
* Provide base Dockerfile to extend at will
* Support for tracker service if there needs to have one (activated by an option)
* Provides an interface to adapt the churn to possible differences

# TODOs
* Imagine a  basic structure to the YAML with a special tree that can get filled by the user for the app parameters
* Create container script to be used with other application
* Refactor `churn.py` to provide an easy way for a user to handle the container creation (For example in JGroups we need to not kill the coordinator etc.)
* Refactor `run_benchmarks.py` to use YAML configuration files everywhere
* Every tracker action (service creation /removal) should be dependant on args.tracker boolean in `run_benchmarks.py`
* Write Guidelines stating that Apps must start all at at time X and stop after X time.
* Write Guidelines stating that Apps must log important information into files
* State that SIGUSR1 cannot be used by the Application