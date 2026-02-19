An Actor plays the role of a destination, recipient or target of a System Output interaction.

--

Here's an example where multiple such targets are specified in an Interaction:

EVMAN ~|| UI, SIO : Door<S1> [ OPENING ]
Here the source Actor is the EVMAN:Door<S1> instance which notifies both the UI and SIO domains, each a [Target Actor](https://github.com/modelint/model-execution/wiki/Target-Actor) that the OPENING state has been entered. In this case the Action Type is bridgeable condition state entry or implicit notification state entry or some such name.

Not all actions have receivers. For example, if we had instead specified the System Output as:

--

Door<S1> [ OPENING ]
We are simply specifying a condition. It occurs and is of interest to the debugger, but it is not directed to any particular destination.

### Identifiers
1. Actor + Role + Interaction

### Attributes

No non-referential attributes.