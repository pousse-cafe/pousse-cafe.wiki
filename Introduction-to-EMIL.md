The [original MIL](https://github.com/jelster/CqrsMessagingTools/wiki/MIL-Walkthrough) cannot be used as such with Pousse-Café which
- does not have explicit command handlers: factories, repositories and runners act as such but also consume events;
- allows direct handling of commands by Aggregates;
- uses named message listeners which are not represented in MIL;
- needs information about the required or optional nature of the issuance of an event or the creation of an aggregate.

Therefore, an extension of MIL called EMIL (Extended MIL) and which takes PC's specificity into account is proposed.

Below is a first example of EMIL.

```
SendCustomerInvoice? -> SendRunner
	@Invoice[send]:
	    :CustomerInvoiceSent! -> . [Communication]
	    :InvoiceAged! ->
	        @InvoiceStatistics[update]
```

The `[string]` operator is added in order to enrich MIL with the possibility of naming things. Removing all `[string]` parts from a EMIL code gives regular MIL (at least in terms of syntax).

`@Invoice[send]` represents message listener `send` of Invoice's aggregate root. As there is a single message listener per message per aggregate root, this information could actually be optional, but it is useful to tell how the aggregate's state is altered by the consumption of the message if the message listener name is "intention revealing" enough.

The `[...]` after ` -> .` expression enables providing the `consumedByExternals` list of `ProducesEvent` annotation.

It is interesting to note that `@InvoiceStatistics[update]` replaces somehow the `*` operator in the original MIL by actually describing a state change.

Next is an example of aggregate creation described with EMIL:

```
CreateInvoice? -> InvoiceFactory[createNew]
InvoiceCreated! -> . [CommunicationSystem]
```

The `ProducesEvent` annotation will go on aggregate root's `onAdd` method.

Above aggregate creations is "required" i.e. it will unconditionally be executed. However, there are cases where creation is optional (e.g. if the aggregate already exists). For this purpose, the operators `#` is introduced. `#` tells that a creation is optional. At the same time, there are situations where several aggregates may be created. The operator `{}` tells that 0 to N instances of an aggregate may be created.

Below two examples, one for optional aggregate creation and one for multiple aggregates creation:

```
[AccountSystem] NewReceivableRegistered! -> #InvoiceFactory[createIfNotAlreadyPresent]
```

```
[AccountSystem] NewReceivablesRegistered! -> {}InvoiceFactory[createMissing]
```

Finally, below is an example of aggregate deletion described with EMIL. In above examples, all event issuances are "required". However, there are cases where issuance is optional. For this purpose, the operator `#` is used as follows:

```
DeleteInvoice? -> InvoiceRepository[removeIfExists]
#InvoiceDeleted! -> . [CommunicationSystem]
```

The `ProducesEvent` annotation will go on aggregate root's `onDelete` method.

In PC, a process may be triggered by an event coming from an domain-external sub-system. In that case, the `[string]` operator can be used to name the origin of the event as shown below:

```
[AccountingSystem] ReceivableOverdue! -> MarkOverdueRunner
	@Invoice[markOverdue]:
 	    :InvoiceMarkedOverdue! -> . [CommunicationSystem]
```

The `[string]` at the beginning of above snippet gives the value of `consumesFromExternal` attribute of MessageListener annotation.