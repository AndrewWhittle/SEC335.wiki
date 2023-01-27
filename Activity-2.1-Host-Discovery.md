# Activity 2.1
## Notes
* `for IP in $(seq 2 50);do ping -c 1 10.0.5.$ip >> sweep.txt; done`
>* IP represents a variable that is passed in replacement for the last section of the IP
>* seq is how many times the loop will repeat