### Identifiers
1. ID
2. Address

### Attributes

#### ID

ACT1, ACT2, ...

**Type:** Actor ID -> ID

#### Address

An unqualified address that can be resolved by the modeling language (metamodel) domain. In other words, the address structure is modeling language specific.  For Shlaer-Mellor Executable UML, for example, we might have an address like:

    EVMAN:ASLEV<S1-3>

Here the structure is domain:class<id> and, in this example, identifies an instance of the ASLEV (Acessible Shaft Level) class in the EVMAN (Elevator Management) domain.

While the ID is useful for local purposes, the string version is more user friendly in notifications.

**Type:** Address -> String

    