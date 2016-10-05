# Roadmap October 2016
## General
* [ ] Define Goal further down the line
* [ ] Choose values to test for (should we test for 60 and 300 only?)

## Testing
* [x] Automate testing
* [ ] Prettify the automated tests
* [ ] Find a nice way to count packets sent (Wireshark?)
* [ ] Check if JMH might be adapted to our project

## Improve Base OpenNebula Image
* [x] Add memory capacity : `GRUB_CMDLINE_LINUX_DEFAULT="cgroup_enable=memory swapaccount=1 quiet"`
* [x] chown data folder

## Code
* [ ] Improve packet size efficiency for the PSS
* [ ] Find a way to fix the max events per packet (MTU?)
* [ ] Check if GZip is used the right way
* [ ] Find a way to pass the delta as a program arg
* [ ] Add argparse4j to JGroupsTester
* [ ] Enhance JGroupsTester run scripts (since we can't use docker swarm we have to "hack" a solution)



