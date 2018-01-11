At the beginning, you need to prepare your environment and set up a test **Northwind** database [https://northwinddatabase.codeplex.com](https://northwinddatabase.codeplex.com).
Let's use a console application to demonstrate the example. Target framework for all projects should be 4.5.1.
* Create a new Console Application project.
![](https://github.com/ziic/dcp-DDD-Foundation/blob/master/docs/images/How%20to%20use%20example_CreateNewConsoleApp.PNG)
* Add a new **“Domain Model”** class library project that represents layer that contains your domain types.
![](https://github.com/ziic/dcp-DDD-Foundation/blob/master/docs/images/How%20to%20use%20example_AddDomainModel.PNG)
* Add **“dcp.DDD.DomainModel”** nuget package to Domain Model project.
![](https://github.com/ziic/dcp-DDD-Foundation/blob/master/docs/images/How%20to%20use%20example_addNugetDomainModel.PNG)
* Add a new **“Infrastructure.Data”** class library project that will contain your types for accessing database (base on EntityFramework). Add the reference to “Domain Model” project.
![](https://github.com/ziic/dcp-DDD-Foundation/blob/master/docs/images/How%20to%20use%20example_AddInfrastructure.PNG)
* Add **“dcp.DDD.DataInfrastructure”** nuget package to “Infrastructure.Data” project.
![](https://github.com/ziic/dcp-DDD-Foundation/blob/master/docs/images/How%20to%20use%20example_AddNugetInfrastructure.PNG)
* Add a data model of **Northwind** database to “Infrastructure.Data” project.
![](https://github.com/ziic/dcp-DDD-Foundation/blob/master/docs/images/How%20to%20use%20example_AddModel.PNG)
* Correctly move _Northwind.tt_ template that generates domain entities to Domain Model project.
![](https://github.com/ziic/dcp-DDD-Foundation/blob/master/docs/images/How%20to%20use%20example_ModelEntities.PNG)
* Extend generated _NorthwindEntities_ class with _IUnitOfWork_ contract.
```csharp
    public partial class NorthwindEntities : IUnitOfWork
    {
        public void Commit()
        {
            SaveChanges();
        }
    }
```
* Add _IOrderRepository_ contract to Domain layer and inherit it from _IRepository<Order>_ that placed in dcp.DDD.DomainModel.dll.
```csharp
public interface IOrderRepository : IRepository<Order>    {    }
```
* Implement this _IOrderRepository_ contract. Create _OrderRepository_ class ant inherit it from _RepositoryBase<Order>_ that placed in _dcp.DDD.DataInfrastructure.dll_.
```csharp
    public class OrderRepository : RepositoryBase<Order>, IOrderRepository
    {
        public OrderRepository(IUnitOfWork unitOfWork) : base(unitOfWork, x => x.OrderID)
        {
        }
    }
```
Note, that you need specify primary key properties of entity when invoke base constructor.

That’s all. Your data access layer is completed.

In next  example you can see examples how to use the repository.
```csharp
    class Program
    {
        static void Main(string[]() args)
        {
            using (var context = new NorthwindEntities())
            {
                 context.Configuration.LazyLoadingEnabled = false;                
                 IOrderRepository orderRepository = new OrderRepository(context);
 
                //find single result by key
                var order = orderRepository.Find(10248);
 
                //find single result projection by key
                var orderProjection = orderRepository.Find(10248, projection: x => new
                {
                    OrderId = x.OrderID,
                    CustomerName = x.Customer.ContactName
                });
 
                //find single result by key with eager loaded Customer association
                order = orderRepository.Find(10248, includePaths: x => x.Customer);
 
                //find single result projection by key with eager loaded Customer association
                var orderProjection2 = orderRepository.Find(10248, projection: x => new
                {
                    OrderId = x.OrderID,
                    Order = x,
                    CustomerName = x.Customer.ContactName
                }, includePaths: x => x.Customer);
 
                //find results by predicate
                var orders = orderRepository.FindBy(x => x.ShipCountry == "Russia");
 
                //find result projections by predicate
                var orderProjections = orderRepository.FindBy(x => x.ShipCountry == "Russia", projection: x => new
                {
                    OrderId = x.OrderID,
                    CustomerName = x.Customer.ContactName
                });
 
                //find result projections by predicate
                var orderProjections2 = orderRepository.FindBy(x => x.ShipCountry == "Russia", projection: x => new
                {
                    OrderId = x.OrderID,
                    CustomerName = x.Customer.ContactName
                }, includePaths: x => x.Customer);
            }
        }
    }
```
Description of all repository’s methods see in documentation.

Of course you can use a dependency injection container and inject your IOrderRepository contract to your services, controllers and etc.

You can download example by [https://github.com/ziic/dcp-DDD-Foundation/releases/download/v1.0.4.2/dcpdddHowToUseExample.zip](https://github.com/ziic/dcp-DDD-Foundation/releases/download/v1.0.4.2/dcpdddHowToUseExample.zip).