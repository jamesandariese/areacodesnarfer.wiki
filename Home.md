Welcome to the areacodesnarfer wiki!

This repository is really just a sample of how one might (rather, uh, interestingly) create a string to string mapper.

By the way, I build this project with `make -j 16` on a mac.  Try it!  While the makefile is hideous, mainly because I forgot how to macroize rules and didn't have time to look it up, do this as clearly and simply in any language other than make and tell me how bad this really is ;)

Anyway, this stdin -> stdout mapper is useful for hadoop streaming.  Assume you have a directory full of files full of area codes and want to know what state those area codes (originally) map(ped) to.

Try this!

    hdfs dfs -put areacodes.txt areacodes.txt
    hadoop jar hadoop-streaming-2.6.0.jar -input areacodes.txt -output states -mapper 'areacodesnarfer' -reducer 'uniq -c' -file areacodesnarfer
    hdfs dfs -cat states/\*