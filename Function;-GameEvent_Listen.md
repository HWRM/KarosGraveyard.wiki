**GameEvent_Listen(\<iEventID\>, \<sCallback\>)**

#### Description
Note: if you run GameEvent_Listen when there’s already another function associated with the same game event, the old registration will be canceled.

#### Arguments
- **\<iEventID\>**: integer, the index of the game event. Any GE_* or NDGE_* constants mentioned above are valid event index. But even if you use a non valid index (like some large index, 1000 or 2000 or so), the game won’t crash or report a error.
- **\<sCallback\>**: string, the name of a callback function. It’s just like how you use Rule_Add(<sFunction>), the only difference is that this time the function won’t be triggered 20 times per second, but only be triggered when the associated event happens.
