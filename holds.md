# holds : object[] (optional)

New holds. One element of this array is one hold. 

## Properties:

### fHoldList : form (required)
You need to create a FormList record for your hold and reference it here. You can either pre-fill this formlist with all the new locations that belong to this hold, or keep the formlist empty and make SUR fill it by setting this formlist in the "fHoldList" property on each of the new locations that belong to this hold (not needed if you fill the formlist yourself).

### sName : string (required)
The name of your hold.

### fCrimeFaction : form (optional)
A Faction record, the so called "crime faction" of your hold (the faction that is reponsible for tracking crimes in this hold). Specifying this property enables the Bounty option for your hold and automatically generates a Jail location for it.