* First we set the delimiter to be set automatically by the system <br>
`string delimiter = System.Globalization.CultureInfo.CurrentCulture.TextInfo.ListSeparator;`

* Then we set the connection <br>
`string connString = @"Server=(localdb)\MSSQLLocalDB; Database = ExampleDatabase; Trusted_Connection = True;";`

* Then we import the data from the database <br>
`List<User> users = ImportData.loadUsers(connString);`

* Then we set the path to go to the SpecialFolder "Documents" <br>
`string path = Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments);`

* Then we set the fullPath with the file name <br>
`fullPath = Path.Combine(path, "exportUsers.csv");;`

* Finally we export the data <br>
`ExportData.ListToCsv(users, fullPath, delimiter);`