# Functions:
##  `ListToCsv<T>` function
### Parameters:
* `IEnumerable<T>` list
* string path
* string separator

### What does it do?
First we get the data properties from a list. <br>
`var props = t.GetProperties();` <br>

This function creates a StringBuilder, in which we save first the column names separated by a delimiter<br>
`var names = props.Select(prop => prop.Name);` <br>
`sb.AppendLine(string.Join(separator, names));`<br>

and then the data in the fields as string. <br>
`var values = props.Select(prop => { return prop.GetValue(item)?.ToString(); });`<br>
`sb.AppendLine(string.Join(separator, values));` <br>

Then it saves everything in a file. <br>
`File.WriteAllText(path, sb.ToString());` <br> 