Similar to killing processes on your own machine, just shell into the instance and kill the desired process running inside the instance.

```
singularity shell instance://my_instance    # Singularity Prompt: Singularity tf2.sif:~> 
ps aufx                                     # Lists all running processes
kill <PID>
```