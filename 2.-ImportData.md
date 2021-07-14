<h1> <i> You need to create a separate function for each table </i> </h1>

***

# Functions:

##  `List<User> loadUsers`
### Parameters:
* string connString

### What does it do?
First we connect to the SQL database with the connection string parameter <br>
`using (SqlConnection conn = new SqlConnection(connString))` <br>

Then we create a new list in which we are going to store our data <br>
`List<User> users = new List<User>();` <br>

Then we write an independent query that selects the data from the table in the database that we use <br>

                    string query = @"
                        SELECT [Id]
                              ,[Username]
                              ,[FirstName]
                              ,[LastName]
                              ,[Email]
                              ,[Address]
                              ,[City]
                              ,[Age]
                          FROM [dbo].[Users]
                    ";
<br>

Then we start to read if there are records <br>
If there are we start to initialize new fields to the class that we have created specifically for this table <br>

                            User user = new User()
                            {
                                Id = dr.GetInt32("Id"),
                                Username = dr.GetString("Username"),
                                FirstName = dr.GetString("FirstName"),
                                LastName = dr.GetString("LastName"),
                                Email = dr.GetString("Email"),
                                Address = dr.GetString("Address"),
                                City = dr.GetString("City"),
                                Age = dr.GetInt32("Age")
                            };

Then we save the new records in the list that we previously created <br>
`users.Add(user);` <br>

Then we return the list <br>
`return users;` <br>