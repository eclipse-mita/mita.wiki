This is a central place of documentation for the state of the implementation of the [new type system](https://github.com/eclipse/mita/issues/50).

# TODO:
- Types: float, double, bool are poorly handled, I only did ints so far. Should be straight forward though.
- Improve ad-hoc polymorphism <-> subtype coercions:
    - Currently we do 4 iterations of resolving subtypes and resolving type classes
    - Find a better criteria on when to stop
- Everything in the ticket
- Substitution application is sort-of slow, maybe check for free vars in substitution first before calling replace on a type
- Ctrl+f "TODO"
- Ctrl+f "Todo"
- Ctrl+f "right now"

# Notes:
PreventRecursionAdapter in org.eclipse.mita.base.typesystem.infra.MitaResourceSet is there since if you call eContainer on a proxy it tries to resolve it, loading the resource etc. This is done even though we didn't *install* proxies: the objects still get marked as such. One thing we should do here is actually unmark proxies as soon as we resolve. Right now the method `resolveReference` in ProgramConstraintFactory does *set* the reference if it finds only one candidate, but it doesn't resolve the proxy status. This probably isn't a good idea though since there might be more than one reference...


