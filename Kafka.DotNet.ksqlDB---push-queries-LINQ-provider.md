This package generates ksql queries from your C# linq queries. You can filter, project and limit your push notifications server side with [ksqlDB push queries](https://docs.ksqldb.io/en/latest/developer-guide/ksqldb-rest-api/streaming-endpoint/)

```
Install-Package Kafka.DotNet.ksqlDB -Version 0.1.0-alpha2
```
```C#
using System;
using Kafka.DotNet.ksqlDB.Extensions.KSql.Linq;
using Kafka.DotNet.ksqlDB.Extensions.KSql.Query;
using Kafka.DotNet.ksqlDB.Sample.Model;

var ksqlDbUrl = @"http:\\localhost:8088";

using var disposable = new KQueryStreamSet<Tweet>(new QbservableProvider(ksqlDbUrl))
  .Where(p => p.Message != "Hello world" || p.Id == 1)
  .Select(l => new { l.Message, l.Id })
  .Take(2)
  .Subscribe(tweetMessage =>
  {
    Console.WriteLine($"{nameof(Tweet)}: {tweetMessage.Id} - {tweetMessage.Message}");
  }, error => { Console.WriteLine($"Exception: {error.Message}"); }, () => Console.WriteLine("Completed"));

Console.WriteLine("Press any key to stop the subscription");

Console.ReadKey();
```

In the above code snippet everything runs in the server side except of the ``` IQbservable<TEntity>.Subscribe``` method. It subscribes to your ksqlDB stream created in the following manner:
```SQL
CREATE STREAM tweets(id INT, message VARCHAR)
  WITH (kafka_topic='tweetsTopic', value_format='json', partitions=1);
```

LINQ code written in C# from the sample is equivalent to this ksql query:
```SQL
SELECT Message, Id FROM Tweets
WHERE Message != 'Hello world' OR Id = 1 
EMIT CHANGES 
LIMIT 2;
```

Run the following insert statement to stream messages with your ksqldb-cli
```
docker exec -it $(docker ps -q -f name=ksqldb-cli) ksql http://localhost:8088
```
```SQL
INSERT INTO tweets (id, message) VALUES (1, 'Hello world');
```
Sample project can be found under [Examples/Kafka](https://github.com/tomasfabian/Joker/tree/master/Samples/Kafka/Kafka.DotNet.ksqlDB.Sample) solution folder in Joker.sln or Joker.DotNet5.sln 



**External dependencies:**
- kafka broker and ksqlDB

CD to [Examples/Kafka](https://github.com/tomasfabian/Joker/tree/master/Samples/Kafka/Kafka.DotNet.ksqlDB.Sample)

run in command line:

```docker compose up -d```


**TODO:**
- [aggregation functions](https://docs.ksqldb.io/en/latest/developer-guide/ksqldb-reference/aggregate-functions/) count and sum with group by 
- [windowed aggregations](https://docs.ksqldb.io/en/latest/concepts/time-and-windows-in-ksqldb-queries/)
- [joining streams and tables](https://docs.ksqldb.io/en/latest/developer-guide/joins/join-streams-and-tables/)
- rest of the [ksql query syntax](https://docs.ksqldb.io/en/latest/developer-guide/ksqldb-reference/select-push-query/) (supported operators etc)
- backpressure support

# Setting query parameters
Default settings:
```C#
var queryParameters = new QueryStreamParameters
{
  Sql = ksqlQuery,
  ["auto.offset.reset"] = "earliest"
};
```
New parameters could be added or existing ones changed by overriding CreateQueryParameters:

```C#
public class TweetsQueryStream : KQueryStreamSet<Tweet>
{
  public TweetsQueryStream(string ksqlDbUrl) 
    : base(new QbservableProvider(ksqlDbUrl))
  {
  }

  protected override QueryStreamParameters CreateQueryParameters(string ksqlQuery)
  {
    var queryParameters = base.CreateQueryParameters(ksqlQuery);

    queryParameters["auto.offset.reset"] = "latest";

    return queryParameters;
  }
}
```
CreateQueryParameters also allows you to intercept the generated ksql query. See ksqlQuery parameter.

### Record (row) class (preview3)
Record class is a base class for rows returned in push queries. It has a RowTime property.

```C#
public class Tweet : Kafka.DotNet.ksqlDB.Extensions.KSql.Query.Record
{
  public string Message { get; set; }
}

new KQueryStreamSet<Tweet>();
```

### Interception of the stream name (preview 3)
The stream name is extracted from the record type name and trivially extended with 's' at the end. 
For example with Person type the following ksql query is generated (FROM {stream_name}):
```SQL
SELECT * FROM Persons EMIT CHANGES;
```

The stream name could be intercepted and changed in the following way:
```C#
public class PeopleQueryStream : KQueryStreamSet<Person>
{
  public PeopleQueryStream(string ksqlDbUrl)
    : base(new QbservableProvider(ksqlDbUrl))
  {
  }

  public override IKSqlQueryGenerator CreateKSqlQueryGenerator()
  {
    return new EnglishKSqlQueryGenerator();
  }

  private class EnglishKSqlQueryGenerator : KSqlQueryGenerator
  {
    //Install-Package Pluralize.NET -Version 1.0.2
    private static readonly IPluralize EnglishPluralizationService = new Pluralizer();

    protected override string InterceptStreamName(string value)
    {
      var baseStreamName = base.InterceptStreamName(value);//trivially adds s to the end of the value

      return EnglishPluralizationService.Pluralize(value);
    }
  }
}
```
Generated ksql:
```SQL
SELECT * FROM People EMIT CHANGES;
```
By overriding InterceptStreamName, the stream name can be changed to the real STREAMs name in ksqldb, in case that the convention does not satisfy your needs.


# ```IQbservable<T>``` extension methods

### Select
Projects each element of a sequence into a new form.
```C#
new TweetsQueryStream(ksqlDbUrl)
  .Select(l => new { l.RowTime, l.Message });
```
Omitting select is equivalent to SELECT *
### Supported data types mapping
|   ksql  |   c#   |
|:-------:|:------:|
| STRING  | string |
| INTEGER | int    |
| BIGINT  | long   |
| DOUBLE  | double |
| BOOLEAN | bool   |

### Where
Filters a sequence of values based on a predicate.
```C#
new TweetsQueryStream(ksqlDbUrl)
  .Where(p => p.Message != "Hello world" || p.Id == 1)
  .Where(p => p.RowTime >= 1510923225000);
```
Multiple Where statements are joined with AND operator. 
```KSQL
SELECT * FROM Tweets
WHERE Message != 'Hello world' OR Id = 1 AND RowTime >= 1510923225000
EMIT CHANGES;
```

Supported operators are:
|   ksql   |           meaning           |  c#  |
|:--------:|:---------------------------:|:----:|
| =        | is equal to                 | ==   |
| != or <> | is not equal to             | !=   |
| <        | is less than                | <    |
| <=       | is less than or equal to    | <=   |
| >        | is greater than             | >    |
| >=       | is greater than or equal to | >=   |
| AND      | logical AND                 | &&   |
| OR       | logical OR                  | \|\| |

### Take (Limit)
Returns a specified number of contiguous elements from the start of a sequence. Depends on the 'auto.topic.offset' parameter.
```C#
new TweetsQueryStream(ksqlDbUrl)
  .Take(2);
```
```SQL
SELECT * from tweets EMIT CHANGES LIMIT 2;
```

### ToObservable moving to [Rx.NET](https://github.com/dotnet/reactive)
The following code snippet shows how to observe messages on the desired [IScheduler](http://introtorx.com/Content/v1.0.10621.0/15_SchedulingAndThreading.html): 

```C#
var ksqlDbUrl = @"http:\\localhost:8088";

using var disposable = new TweetsQueryStream(ksqlDbUrl)        
  .Take(2)     
  .ToObservable() //client side processing starts here lazily after subscription
  .ObserveOn(System.Reactive.Concurrency.DispatcherScheduler.Current)
  .Subscribe(new TweetsObserver());
```
Be cautious regarding to server side and client side processings:
```C#
Extensions.KSql.Linq.IQbservable<Tweet> queryStream = new TweetsQueryStream(ksqlDbUrl).Take(2);

System.IObservable<Tweet> observable = queryStream.ToObservable();

//All reactive extension methods are available from this point.
//The not obvious difference is that the processing is done client side, not server side (ksqldb) as in the case of IQbservable:
observable.Throttle(TimeSpan.FromSeconds(3)).Subscribe();
```

### ToQueryString
ToQueryString is helpful for debugging purposes. Returns the generated ksql query without executing it.
```C#
var ksql = new TweetsQueryStream(ksqlDbUrl).ToQueryString();

//prints SELECT * FROM tweets EMIT CHANGES;
Console.WriteLine(ksql);
```