# Before we get started...

Here are a couple of very simple classes to represent your domain that we'll use through many of the examples to demonstrate the power and concepts of Its.Log. Feel free to skip and refer back if necessary as you learn from the examples.

```csharp

public class Movie
{
    public string Title { get; set; }

    public IEnumerable<Person> Stars { get; set; }

    public Person Director { get; set; }

    public int Year { get; set; }

    public static readonly Movie StarWars = new Movie
    {
        Title = "Star Wars: Episode IV - A New Hope",
        Director = Person.GeorgeLucas,
        Stars =
            new[]
            {
                Person.CarrieFisher, 
                Person.HarrisonFord,
                Person.MarkHamill
            },
        Year = 1977,
        FullCast = new[]
        {
            new Person { Name = "Mark Hamill" },
            new Person { Name = "Harrison Ford" },
            new Person { Name = "Carrie Fisher" },
            new Person { Name = "Peter Cushing" },
            new Person { Name = "Alec Guinness" },
            new Person { Name = "Anthony Daniels" },
            new Person { Name = "Kenny Baker" },
            new Person { Name = "Peter Mayhew" },
            new Person { Name = "David Prowse" },
            new Person { Name = "James Earl Jones" }
        },
    };

    public IEnumerable<Person> FullCast { get; set; }
}

public class Person
{
    public string Name { get; set; }

    public DateTime DateOfBirth { get; set; }

    public IEnumerable<Movie> Movies { get; set; }

    public static readonly Person GeorgeLucas = new Person
    {
        Name = "George Lucas",
        DateOfBirth = new DateTime(1944, 5, 14)
    };

    public static readonly Person CarrieFisher = new Person
    {
        Name = "Carrie Fisher",
        DateOfBirth = new DateTime(1956, 10, 21)
    };

    public static readonly Person HarrisonFord = new Person
    {
        Name = "Harrison Ford",
        DateOfBirth = new DateTime(1942, 7, 13)
    };

    public static readonly Person MarkHamill = new Person
    {
        Name = "Mark Hamill",
        DateOfBirth = new DateTime(1951, 9, 25)
    };
}
``` 

#Basic usage

An important concept to understand early is that an Its.Log statement does not actually log anything.

'What? A logging library that doesn't log? Then why bother?'

Its.Log separates the concerns of sending notifications that something should be logged from the concern of pushing the data to some store. It concentrates on how you instrument your code with logging statements and gives you a powerful separation of concerns so you can create effective centralized policies for how different situations are handled including the ability to dial up or down your logging requirements dynamically if necessary. It allows you to use your favorite logging library to handle serializing your data to disk or send it over the network. This will become clearer what this means with some examples so let's jump in.

```csharp
// the simplest log statement looks like this
// it fires an event and until you subscribe to that event, nothing will get logged here
Log.Write(Movie.StarWars);

// subscribe to the event like this
Log.EntryPosted += (sender, e) => { Console.WriteLine(e.LogEntry.ToLogString()); };

// now the first statement will write this to the console:
// { Information: CallingType = [null] | CallingMethod =  | Subject = Playground.Movie | TimeStamp = 2015-07-09 15:49:05Z | Params = {  } }
```

We will refer to this event handler as the "log policy." It is in the policy where you will configure your logging rules. The write statements are embedded with your logic and are technically instrumentation but it is still common to refer to these statements as "logging". Just keep in mind that this is not technically logging to disk even though that is typically the end result.

```csharp
// Compare the output of this with the next statement
Log.Write(Movie.StarWars);
// { Information: CallingType = [null] | CallingMethod =  | Subject = Playground.Movie | TimeStamp = 2015-07-09 15:49:05Z | Params = {  } }

// Extra data is added about the calling method and type
Log.Write(() => Movie.StarWars);
// { Information: CallingType = ItsLogDemo | CallingMethod = BasicLogging | Subject = Playground.Movie | TimeStamp = 2015-07-09 15:49:05Z | Params = {  } }
```

Its.Log is optimized for performance and reflecting to detect a stack trace is both slow and unreliable in optimized builds. Using the lambda expression allows Its.Log to efficiently gather the stack trace so you should prefer it to the first example.

More to follow...