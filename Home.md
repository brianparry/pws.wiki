TODO:
1) Add unit tests for Observer, Davis, and WUnderground classes.

2) Add handling for loss of network connectivity.
    * Emit observations that were recorded during network outage.

3) Add handling for loss of console connectivity or downtime.
    * Get unrecorded observations from console memory.
    * Replay these observations and emit them.

4) Ubuntu upstart script.

5) Windows / Mac ???


