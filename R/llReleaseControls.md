# [Function](functions): llReleaseControls();
Stops taking inputs (previously acquired via [[llTakeControls]]) from the avatar, dequeuing any remaining control events and revoking the PERMISSION_TAKE_CONTROLS permission.

## Caveats
* In some cases, calling llReleaseControls() in one script can affect the controls of other script which has also captured the same control bit on the same agent.

## See Also
### Functions
* llTakeControls
### Events
* control
