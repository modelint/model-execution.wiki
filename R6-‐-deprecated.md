

## R6 / Mc:Mc-1

[[System Interaction]] targets _zero, one or many_ [[Actor]]

[[Actor]] is the target of _zero, one or many_ [[System Interaction]]

---

An interaction may be directed at multiple receivers, destinations, or as we're calling them, 'targets'.

Here's an example where multiple such targets are specified in a System Interaction:

    EVMAN ~|| UI, SIO : Door<S1> [ OPENING ]

Here the source Actor is the `EVMAN:Door<S1>` instance which notifies both the `UI` and `SIO` domains, each a [[Target Actor]] that the `OPENING` state has been entered. In this case the Action Type is `bridgeable condition state entry` or `implicit notification state entry` or some such name.

Not all actions have receivers. For example, if we had instead specified the System Output as:

    Door<S1> [ OPENING ]

We are simply specifying a condition. It occurs and is of interest to the debugger, but it is not directed to any particular destination.

That said, it is tough to think of a case where a System Input would not have a target.

Similarly, it is unlikely that a System Output would not be initiated by some source Actor.