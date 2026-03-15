Throughout the model execution process we use PyRAL to set relational variables which, are in fact, tcl variables in TclRAL.

For example, we might want to look up information about the executing Lifecycle State Activity and save it for future reference.

So we use PyRAL to restrict the appropriate Lifecycle_Activity relvar on an Anum (activity number) and domain (domain name).

```python
R = f"Anum:<{anum}>, Domain:<{self.state_machine.domain.name}>"  # Compose the restriction as a string
Relation.restrict(db=mmdb, relation='Lifecycle Activity', restriction=R)  # Provide it to the PyRAL restrict method
lifecycle_activity_r = Relation.rename(db=mmdb, names={"Anum": "Activity"}, svar_name=rv_name)  # Save result as python variable
```
This yields a relation with a single tuple representing information about our Lifecycle Activity, like this:

    -- Lifecycle_Activity --
    +--------+---------------------+---------------------------+
    | Anum   | Domain              | Executing_instance_flow   |
    +========+=====================+===========================+
    | A40    | Elevator Management | F1                        |
    +--------+---------------------+---------------------------+

We could just save the result of that query in a python structure. 
And in the last line of the code above, we have assigned this result to the `lifecycle_activity_r` python variable. (by convention, I use the _r suffix to indicate that the variable holds a relational result). This is useful when we want to pick data out of any returned tuples. For example, we might want to grab the label of the executing instance flow (the instance executing our activity) and save it as a python variable.

Here's the complete result saved in a python variable with a header and body dictionary.

```
RelationValue(name='^relation', header={'Anum': 'string', 'Domain': 'string', 'Executing_instance_flow': 'string'}, body=[{'Anum': 'A40', 'Domain': 'Elevator Management', 'Executing_instance_flow': 'F1'}])
```

You can see the header and body components of the relation in the structure above.  You might also notice the `^relation` name at the beginning. We'll get to that first part later on, so try to ignore it for now.

Assuming a single tuple, as we have here, we can grab the label like so:
```python
xi_flow_name = lifecycle_activity_r.body[0]['Executing_instance_flow']
```

And our variable xi_flow_name would hold the string 'F1'.

But we often want to retain the original query result as a relation variable in TclRAL so that we can use it as a jumping point for more queries.  We may want, for example, to apply the rename operation in preparation for doing a semijoin with some other metamodel class relvar. TclRAL can't do anything with our python variable, but we can tell TclRAL, via PyRAL, to save the query result using some relational variable name of our choosing. Later we can instruct TclRAL to input that variable into further relational operations.

So let's change our code accordingly:

```python
R = f"Anum:<{anum}>, Domain:<{self.state_machine.domain.name}>"
Relation.restrict(db=mmdb, relation='Lifecycle Activity', restriction=R)
lifecycle_activity_r = Relation.rename(db=mmdb, names={"Anum": "Activity"}, svar_name=rv_name)

``` 
Note that the second line is no longer assigned to a python _r variable. We just perform the restrict operation, but where is the result?
PyRAL automatically saves the result of each query using the TclRAL variable ^relation.  Scroll up and look at the header/body result and you can see that
