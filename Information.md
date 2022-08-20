# Information

## Example of all features:

`Savecore.AddFlag("ignore:000002");
string file = @"C:\Users\besta\Desktop\test.save";
Savecore.CreateSave(file);
Savecore.AddValueToSave(file, "value", "Test Value", SaveCore.ValueType.String);
Console.WriteLine(Savecore.ReadValueFromSave(file, "value", SaveCore.ValueType.String));`