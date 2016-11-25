# Roadmap November 2016
## General
* [x] Improve code documentation
* [x] Improve code structure for reusability
* [ ] Find out exactly what metrics we want to show

## Testing
* [x] Run tests for churn
* [x] Improve drastically the benchmarking scripts
* [x] Improve log parsing scripts

## Report
* [x] Create figures
* [ ] Start working on basic sections structure
* [ ] Start working on basic explanation for figures


# Roadmap October 2016
## General
* [x] Define Goal further down the line
* [X] Choose values to test for (should we test for 60 and 250 only?)
* [x] Run tests for no churn values

## Testing
* [x] Automate testing
* [x] Prettify the automated tests
* [x] Find a nice way to count packets sent (Wireshark?)
* [x] Check if JMH might be adapted to our project

## Improve Base OpenNebula Image
* [x] Add memory capacity : `GRUB_CMDLINE_LINUX_DEFAULT="cgroup_enable=memory swapaccount=1 quiet"`
* [x] chown data folder

## Code
* [x] Improve packet size efficiency for the PSS
* [x] Find a way to fix the max events per packet (MTU? or just use 576 ? or just 1400 ?) (probably either 1400 or 576)
* [x] Check if GZip is used the right way (We don't anymore)
* [x] Find a way to pass the delta as a program arg
* [x] Add argparse4j to JGroupsTester
* [x] Enhance JGroupsTester run scripts (since we can't use docker swarm we have to "hack" a solution)



