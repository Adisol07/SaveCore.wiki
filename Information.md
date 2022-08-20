# Information

## Example of all features:

Adding Flag: `Savecore.AddFlag("ignore:000002");`

Creating .save file: `Savecore.CreateSave(@"C:\Users\_USERNAME_\Desktop\test.save");`

Adding value to .save file: `Savecore.AddValueToSave(@"C:\Users\_USERNAME_\Desktop\test.save", "value", "Test Value", SaveCore.ValueType.String);`

Reading value from .save file: `string value = Savecore.ReadValueFromSave(@"C:\Users\_USERNAME_\Desktop\test.save", "value", SaveCore.ValueType.String)`
