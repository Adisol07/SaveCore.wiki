# Information

## Example of all features:

`using SaveCore;`
`using System.Text;`

`namespace ConsoleApp1`
`{`
    `internal class Program`
    `{`
        `static void Main(string[] args)`
        `{`
            `Savecore.AddFlag("ignore:000002");`
            `string file = @"C:\Users\_USERNAME_\Desktop\test.save";`
            `Savecore.CreateSave(file);`
            `Savecore.AddValueToSave(file, "value", "Test Value", SaveCore.ValueType.String);`
            `Console.WriteLine(Savecore.ReadValueFromSave(file, "value", SaveCore.ValueType.String));`

            `Console.ReadLine();`
        `}`
    `}`
`}`