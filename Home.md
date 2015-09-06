TODO:

1. Add unit tests for Observer, Davis, and Wunderground classes.
2. Update / add additional documentation.
3. Add handling for loss of network connectivity.
  * Emit observations that were recorded during network outage.
4. Add handling for loss of console connectivity or downtime.
  * Get unrecorded observations from console memory.
  * Replay these observations and emit them.
5. Ubuntu upstart script.
6. Windows / Mac ???


