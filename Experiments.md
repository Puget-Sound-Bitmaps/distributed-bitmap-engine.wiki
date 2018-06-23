We need to decide what experiments to run, and how to illustrate their results.
Some ideas:

- Ring vs Jump vs Static Partition
<br><t> **Issue:** Jump/SP are not currently in development.
- Choice of query plan (Unistar, Multistar, Starfish, Iter-Prim)
<br><t> **Issue:** Only "Starfish" is implemented in C. The others were coded in Python and we haven't been able to integrate the script yet.
- Fault tolerance: pull the plug on one node and see what happens. Try this at lots of different points (while doing commits, queries)
<br><t> This is the one I (Sam) would like to focus on.