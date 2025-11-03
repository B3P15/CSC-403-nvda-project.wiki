Author: Logan Coker<br>

## Description
Referenced Issue: [Here](https://github.com/nvaccess/nvda/issues/19101)<br>
* After turning on the new AI image captioning, if you restart NVDA, it would have a delayed message informing the user the setting was on.
* Some discussion on the issue basically ended with the agreement that this message was unnecessary in the first place.  
## What Went Right
* It was an easy issue to find and a short change to actually make. One line of code. 
* located in _localCaptioner/imageDescriber.py under def _loadModel
## What Went Wrong
* Short, easy issue, overestimated hours
