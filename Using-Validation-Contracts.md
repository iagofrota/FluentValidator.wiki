## Design By Contracts
Every time you put an IF on your code, you increase it's complexty and make it more difficult to test. Also, if you check your code, you'll see that most IF's you have is take some action over built-in types (String, Int, Float, Decimal, Double...).

Instead of checking if two strings are the same, every time you need, why not create a method to do it, test it and make it available to your projects. This is a part of our Validation Contract class.

## Validation Contract
This was our last sample:

```C#
public class Customer : Notifiable
{
    public Customer(string firstName, string lastName)
    {
        FirstName = firstName;
        LastName = lastName;

        if(FirstName.Length < 3)
            AddNotification("FirstName", "FirstName is invalid");

        if (LastName.Length < 3)
            AddNotification("LastName", "LastName is invalid");
        }

    public string FirstName { get; private set; }
    public string LastName { get; private set; }
}
```

If we start a new class, probably we will need to check if some other string is greater than some value.
Let's use our Validation Contract, and although you can use it inside your class, I prefer to use in a separated class, so we first need to remove Notifiable from our Customer class, since we're gonna create a contract to it, that will have the validations:

```C#
public class Customer
{
    public Customer(string firstName, string lastName)
    {
        FirstName = firstName;
        LastName = lastName;
    }

    public string FirstName { get; private set; }
    public string LastName { get; private set; }
}
```

Now, let's create a new contract:

```C#
public class CustomerContract : IContract
{
    public ValidationContract Contract { get; }

    public CustomerContract(Customer customer)
    {
        Contract = new ValidationContract()
            .Requires()
            .HasMinLen(customer.FirstName, 3, "FirstName", "First Name should have at least 3 chars")
            .HasMaxLen(customer.FirstName, 3, "FirstName", "First Name should not have more than 3 chars")
            .HasMinLen(customer.LastName, 3, "LastName", "Last Name should have at least 3 chars")
            .HasMaxLen(customer.LastName, 3, "LastName", "Last Name should not have more than 3 chars");
    }
}
```

## Checking the Contract
With your contract created, just instantiate it and pass a Customer to be validated:

```C#
var customer = new Customer("", "");
var customerContract = new CustomerContract(customer);

if (!customerContract.Contract.IsValid)
    Console.WriteLine("Your data is invalid");

foreach (var item in customerContract.Contract.Notifications)
    Console.WriteLine(item.Message);
```

The result is exactly the same of using Notification, but with an external contract and less IF's.