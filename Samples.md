# Installation instructions
Set (multiple) startup project(s):
* WPF (NET Core 3.1 and NET Framework 4.72) with EntityChangesViewModel example (Joker.WPF.Sample.csproj). If the OData service is running, you can run multiple WPF instances and all will be refreshed via PubSub after Http POST, PATCH, PUT or DELETE.
* OData server with SqlTableDependencyRedisProvider (SelfHostedODataService.csproj)
* Console app with SqlTableDependencyProvider and SqlTableDependencyRedisProvider  (SqlTableDependency.Extensions.Sample.csproj)

# Docker:
### Install Docker:
https://www.docker.com/products/docker-desktop

### Run MS SQL Server 2017 latest:

docker run --name sql -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=<YourNewStrong@Passw0rd>" -p 1401:1433 -d mcr.microsoft.com/mssql/server:2017-latest

### Run Redis latest:

docker run --name redis-server -p 6379:6379 -d redis

Test redis:

docker run -it --name my-redis-cli --link redis-server:redis --rm redis redis-cli -h redis -p 6379

redis:6379> SET myKey Test

OK

redis:6379> GET myKey

"Test"

# Examples Entity Framework migrations:
Package Manager Console (Default project => Examples\Samples.Data):

Update-Database -ConnectionString "Server=127.0.0.1,1401;User Id = SA;Password=<YourNewStrong@Passw0rd>;Initial Catalog = Test;" -ConnectionProviderName "System.Data.SqlClient" -ProjectName Sample.Data -verbose