# Errors

***

* ## Error: 000000
> ### Information: Unexpected error
> ### Cannot be evoked

* ## Error: 000001
> ### Information: FileName not exist
> ### Evoke:
> `SaveCore.Savecore.WriteToDat(_Invalid fileName_, "Test");`

* ## Error: 000002
> ### Information: FileName already exist
> ### Ignore flag: _ignore:000002_
> ### Evoke:
> `SaveCore.Savecore.CreateDat(_Already existing fileName_);`

* ## Error: 000003
> ### Information: Value not exist
> ### Evoke:
> `SaveCore.Savecore.ReadValueFromSave(string fileName, _Invalid name_, ValueType type);`

* ## Error: 000004
> ### Information: Value already exist
> ### Ignore flag: _Not for now!_
> ### Evoke:
> `SaveCore.Savecore.AddValueToSave(string fileName, _Already existing fileName_, object value, ValueType type);`

* ## Error: 000005
> ### Information: ValueType is invalid
> ### Evoke:
> _Not documented for now!_

* ## Error: 000006
> ### Information: Flag is invalid
> ### Evoke:
> `SaveCore.Savecore.AddFlag(_Invalid flagName_);`