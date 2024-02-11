### URI Scheme Examples

> TBC: what URI scheme format are we shipping?

### Transaction

#### Current

```c
algorand://
	RCN4XS53BDBHG76TDMIHUGSXGXRIBS3YKYCDYYK7NUERX6XLFOLFZCCCHI
		?amount=150000
```


#### Path + Query

```c
algorand://
	account/
		KREOFZLBZNCFTBNY4NQQMYZHPZLCCHR66FKZ3DQPXY6BIXXL4YIS232YAU
			?action=send
			&amount=150000
```

This example uses a hierarchical path to specify the account initiating the transaction, and employs query parameters to detail the action (send) and the amount of the transaction. 

###### Pro's

- Readability 
- Maps directly to the action being performed

###### Con's

- TBC



##### Query

```c
algorand://
	transaction
	?type=pay
	&amount=150000
	&from=KREOFZLBZNCFTBNY4NQQMYZHPZLCCHR66FKZ3DQPXY6BIXXL4YIS232YAU
	&to=TESTKHUQJXXNSDSTCIY35GL3XMLFWNFEYH3HNATVGBURZR7XJP7C6EYM6Y
```

This example uses a query-based format where the type of transaction (pay), the amount, the sender's address (from), and the recipient's address (to) are specified as query parameters. 

Pro's:

- More flexible and generic

Con's:

- TBD

#### Transaction Reference 

```c
algorand://
	transaction
		?type=pay
		&amt=150000
		&snd=KREOFZLBZNCFTBNY4NQQMYZHPZLCCHR66FKZ3DQPXY6BIXXL4YIS232YAU
		&rcv=TESTKHUQJXXNSDSTCIY35GL3XMLFWNFEYH3HNATVGBURZR7XJP7C6EYM6Y
		&gh=SGO1GKSzyE7IEPItTxCByw9x8FmnrCDexi9/cOUJOiI=
```


This example uses Algorand's transaction property naming conventions specified as query parameters.

Pro's:
- Compact (is this a pro?!)
- Aligns with the terminology used in Algorand's transaction fields

Con's:

- TBD


#### Opt-In

> TBC

### Current

```c
algorand://
	?amount=0
	&asset=767565529
```
