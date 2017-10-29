## Grouping Notifications
You can group notifications by passing any Notifiable object to it.

```C#
static void Main(string[] args)
{
    var name = new Name("André", "Baltieri");
    var customer = new Customer(name, "123456789");
    var handler = new Handler();

    handler.AddNotifications(name);
}
```

Also you can pass as many Notifiable as you want...

```C#
static void Main(string[] args)
{
    var name = new Name("André", "Baltieri");
    var email = new Email("andrebaltieri@gmail.com");
    var document = new Document("123456789");
    var customer = new Customer(name, document, email);
    var handler = new Handler();

    handler.AddNotifications(name, document, email, customer);
}
```

## Grouping Notifications on Contracts
You can group notifications inside your contracts too, using Concat method.

```C#
public class Invoice : Aggregate
{
    public int Code { get; private set; }
    public DateTime Date { get; private set; }
    public decimal Value { get; private set; }
    public Address Address { get; private set; }

    // Internal Validation
    protected override IEnumerable<Notification> Validations()
    {
        return new ValidationContract()
            .Requires()
            .Concat(Address) // Concat Address Validations
            .IsGreaterThan(Code, 0, "Code", "Code is required")
            .IsGreaterThan(Date, DateTime.MinValue, "Date", "Date is required")
            .Notifications;
    }
}

public class Address : Entity
{
    public string Value { get; private set; }

    // Internal Validation
    protected override IEnumerable<Notification> Validations()
    {
        return new ValidationContract()
            .Requires()
            .IsNotNullOrEmpty(Name, "Address", "Address is required")
            .Notifications;
    }
}
```