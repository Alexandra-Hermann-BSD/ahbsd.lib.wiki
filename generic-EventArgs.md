# generic EventArgs

EventArgs is the superclass of all EventArgs, but there was a very simple thing missing: an EventArg with one value.
To do that for various types, I just created:

`public class EventArgs<T> : EventArgs…`

so if any event that should be used uses the `EventHandler<T>, for T EventArgs<T>` could be used.