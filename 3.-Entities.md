# You need to create separate classes for each table
## The fields of the table must match the fields of the class

***

### Example class:

    public class User
    {
        public int Id { get; set; }
        public string Username { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string Email { get; set; }
        public string Address { get; set; }
        public string City { get; set; }
        public int Age { get; set; }
    }

For the table Users in our database

    CREATE TABLE [dbo].[Users](
	     [Id] [int] IDENTITY(1,1) NOT NULL,
	     [Username] [nvarchar](32) NOT NULL,
	     [FirstName] [nvarchar](16) NOT NULL,
	     [LastName] [nvarchar](16) NOT NULL,
	     [Email] [varchar](320) NOT NULL,
	     [Address] [nvarchar](64) NOT NULL,
	     [City] [nvarchar](32) NOT NULL,
	     [Age] [int] NOT NULL