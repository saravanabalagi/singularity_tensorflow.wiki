To start the jupyter server,

 ```
singularity run --app jupyter instance://jupyter 0,1
```
This jupyter server will use only GPUs 0 and 1. Change appropriately.

#### Checking running Servers, Tokens and Server Logs
```
singularity run --app jupyter_servers instance://jupyter
singularity run --app jupyter_logs instance://jupyter
```
`jupyter_logs` app will take you inside [tmux](https://github.com/tmux/tmux/wiki) (detached screen). 
- To exit, use <kbd>Ctrl</kbd>+<kbd>B</kbd>, then <kbd>D</kbd>
- To switch tabs, use <kbd>Ctrl</kbd>+<kbd>B</kbd>, then <kbd>N</kbd>

#### Port Forwarding

You may want to edit the notebook remotely in your machine. To do so, start the jupyter notebook server using above instructions and run the following command in your machine:

```sh
ssh -NfL localhost:8000:localhost:8888 remote-machine.ip.address
#                     |           |
#   [desired local port]          [remote port where server is running]
```
Then run `localhost:8000` in a browser on your machine to view/edit the notebooks. This command forwards the port 8000 in your machine to the server's port 8888.

## Note

- `Jupyter` app will create a temporary folder at `~/.container/jupyter` (check `CONTAINER_RUNTIME_DIR` env variable in the definition file) or `~/.jupyter` in the host machine (not inside the container!) where notebook tokens and other ephemeral information will be stored. 