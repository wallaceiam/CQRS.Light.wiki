## Our First Command and Event

All scenarios start with the opening of a tab, so we'll start there. First, we define the TabOpened event. It has a unique ID for the tab being opened, the table number the customers are located at, and the waiter(ess) who is serving the table.

```csharp
public class TabOpened
{
    public Guid TabId { get; protected set; }
    public int TableNumber { get; protected set; }
    public string Waiter { get; protected set; }

    public TabOpened(Guid tabId, int tableNumber, string waiter)
    {
        this.TabId = tabId;
        this.TableNumber = tableNumber;
        this.Waiter = waiter;
    }
}
```

None of the infrastructure in CQRS.Light requires events to inherit from a particular base class. The only requirement comes from its various event store bindings, which require a **field Id of type Guid**.

The command looks very similar, in this particular case:

```csharp
public class OpenTab
{
    public Guid TabId { get; protected set; }
    public int TableNumber { get; protected set; }
    public string Waiter { get; protected set; }

    public OpenTab(Guid tabId, int tableNumber, string waiter)
    {
        this.TabId = tabId;
        this.TableNumber = tableNumber;
        this.Waiter = waiter;
    }
}
```
Once again, there is no inheritance requirement, but we again require a **field Id of type Guid**, to identify the aggregate the command is aimed at.

The setters are protected as an event should be immutable.

On conventions, you may wonder whether we should suffix our command and event type names with Command and Event. The answer is that no, it just creates noise. It turns out that humans are really rather good at knowing if a verb is an imperative ("Cook me a spicy burrito!") or in the past tense ("I cooked you a spicy burrito, but then my chihuahua ate it").

## Building Our First Test

Before we can write tests we need to declare a class for our aggregate:

```csharp
public class TabAggregate : AggregateRoot
{
    public TabAggregate(IAggregateBus aggregateBus)
        :base(aggregateBus)
    {
    }

    public Task OpenTab(Guid id, int tableNumber, string waiter)
    {
        return Task.FromResult<object>(null);
    }
}
```

The only requirement here is that TabAggregate inherit from AggregateRoot AND implement a public constructor accepting IAggregateBus.  The AggregateRoot base class holds the aggregate's Id and a little infrastructure related to event application (hence the dependency on IAggregateBus).

At this point we're ready to stub in a test class and write an initial test

```csharp
[TestClass]
public class TabTests : BDDTest<TabAggregate>
{
    [TestMethod]
    public void CanOpenANewTab()
    {
        var testId = Guid.NewGuid();
        var testTable = 42;
        var testWaiter = "Derek";

        Given()
        .When(x => x.OpenTab(testId, testTable, testWaiter))
        .Then(new TabOpened(testId, testTable, testWaiter));
    }
}
```

The test says that **given** we have no event history for the tab, **when** the OpenTab method is called, **then** we expect a TabOpened event to be produced.

## From Fail to Pass

We can already run our first test. And, predictably, it fails.

Happily, however, the error it fails with gives us a big hint what to do next:

```
Test Name:	CanOpenANewTab
Result Message:	Assert.Fail failed. No events raised; expected at least TabOpened to be raised.
```

Let's go about implementing the TabAggregate's OpenTab method:

```csharp
public class TabAggregate : AggregateRoot
{
    public TabAggregate(IAggregateBus aggregateBus)
        :base(aggregateBus)
    {
    }

    public async Task OpenTab(Guid id, int tableNumber, string waiter)
    {
        await this.PublishAndApplyEventAsync<TabOpened>(
            new TabOpened(id, tableNumber, waiter));
    }
}
```

And now we can rerun our test.  Still red?!  But at least it gives us another hint as to what to do next.

Test Name:	CanOpenANewTab
Result Message:	
Test method CQRS.Light.Tutorial.Tests.TabTests.CanOpenANewTab threw exception: 
System.ApplicationException: CQRS.Light.Core.AggregateRoot -> ApplyEventOnAggregate: Failed to apply event on aggregate type: CQRS.Light.Tutorial.TabAggregate through reflection. Event type CQRS.Light.Tutorial.Events.TabOpened did not get applied. _Are you missing a private ApplyEvent(CQRS.Light.Tutorial.Events.TabOpened @event) on CQRS.Light.Tutorial.TabAggregate?_ ---> System.NullReferenceException: Object reference not set to an instance of an object.

So lets implement some more

```csharp
public class TabAggregate : AggregateRoot
{
    public TabAggregate(IAggregateBus aggregateBus)
        :base(aggregateBus)
    {

    }

    public int TableNumber { get; private set; }
    public string Waiter { get; private set; }

    public async Task OpenTab(Guid id, int tableNumber, string waiter)
    {
        await this.PublishAndApplyEventAsync<TabOpened>(
            new TabOpened(id, tableNumber, waiter));
    }

    private void ApplyEvent(TabOpened @event)
    {
        this.Id = @event.TabId;
        this.TableNumber = @event.TableNumber;
        this.Waiter = @event.Waiter;
    }
}
```

So what do we have going on? The OpenTab method creates a new event TabOpened and then will publish and apply the event on the event bus.  Behind the scenes, the event bus will record this event occurred and then call the ApplyEvent method on the Aggregate once the event has been record.  

If you want to restore the aggregate, the event bus simply iterates over all the recorded events and called the appropriate ApplyEvent method.  Pretty cool.

## Taking Orders

Next, we'll look at the process of taking orders. First up, we'll define the DrinksOrdered and FoodOrdered events.

```csharp
public class OrderedItem
{
    public int MenuNumber { get; set; }
    public string Description { get; set; }
    public bool IsDrink { get; set; }
    public decimal Price { get; set; }
}

public class DrinksOrdered
{
    public Guid TabId { get; protected set; }
    public List<OrderedItem> Items { get; protected set; }

    public DrinksOrdered(Guid tabId, List<OrderedItem> items)
    {
        this.TabId = tabId;
        this.Items = items;
    }
}

public class FoodOrdered
{
    public Guid TabId { get; protected set; }
    public List<OrderedItem> Items { get; protected set; }

    public FoodOrdered(Guid tabId, List<OrderedItem> items)
    {
        this.TabId = tabId;
        this.Items = items;
    }
}
```

They share the OrderedItem class. While it is important that events remain independent of each other, re-use of this kind is not problematic.

The command is unsurprising:

```csharp
public class PlaceOrder
{
    public Guid TabId { get; protected set; }
    public List<OrderedItem> Items { get; protected set; }

    public PlaceOrder(Guid tabId, List<OrderedItem> items)
    {
        this.TabId = tabId;
        this.Items = items;
    }
}
```

Now for the test. The tab should be opened before placing an order. At this point, we realize that we didn't identify that failure mode earlier. That's fine; the process of writing tests often brings about such clarifications. So we add an exception type:

```csharp
public class TabNotOpen : Exception
{
}
```

You can create a file per exception type, but it can be much less clutter to create an Exceptions.cs and put all of the exceptions for an aggregate into it. Next, we write a test:

```csharp
[TestMethod]
public void CanNotOrderWithUnopenedTab()
{
    var testDrink = new OrderedItem() { Description = "Test Drink", IsDrink = true, MenuNumber = 4, Price = 5.0M };

    Given()
    .When(x => x.PlaceOrder(new List<OrderedItem> { testDrink }))
    .ThenFailWith<TabNotOpen>();
}
```

Let's implement the minimum to make the test pass:

```csharp
public async Task PlaceOrder(List<OrderedItem> items)
{
    throw new TabNotOpen();
}
```

With that detail taken care of, now it's time to write some more interesting tests. We map out three cases of ordering: just drinks, just food, and a mix of food and drink. We want to make sure that items are categorized into the correct events, and that empty drink or food order events are not emitted.

```csharp
[TestMethod]
public void CanPlaceDrinksOrder()
{
    var testId = Guid.NewGuid();
    var testTable = 42;
    var testWaiter = "Derek";
    var testDrink1 = new OrderedItem() { Description = "Test Drink 1", IsDrink = true, MenuNumber = 4, Price = 5.00M };
    var testDrink2 = new OrderedItem() { Description = "Test Drink 2", IsDrink = true, MenuNumber = 5, Price = 5.95M };

    Given(new TabOpened(testId, testTable, testWaiter))
    .When(x => x.PlaceOrder(new List<OrderedItem> { testDrink1, testDrink2 }))
    .Then(new DrinksOrdered(testId, new List<OrderedItem> { testDrink1, testDrink2 }));
}

[TestMethod]
public void CanPlaceFoodOrder()
{
    var testId = Guid.NewGuid();
    var testTable = 42;
    var testWaiter = "Derek";
    var testFood1 = new OrderedItem() { Description = "Test Food 1", IsDrink = false, MenuNumber = 8, Price = 10.95M };
    var testFood2 = new OrderedItem() { Description = "Test Food 2", IsDrink = false, MenuNumber = 9, Price = 15.95M };

    Given(new TabOpened(testId, testTable, testWaiter))
    .When(x => x.PlaceOrder(new List<OrderedItem>() { testFood1, testFood2 }))
    .Then(new FoodOrdered(testId, new List<OrderedItem>() { testFood1, testFood2 }));
}

[TestMethod]
public void CanPlaceFoodAndDrinkOrder()
{
    var testId = Guid.NewGuid();
    var testTable = 42;
    var testWaiter = "Derek";
    var testFood1 = new OrderedItem() { Description = "Test Food 1", IsDrink = false, MenuNumber = 8, Price = 10.95M };
    var testDrink2 = new OrderedItem() { Description = "Test Drink 2", IsDrink = true, MenuNumber = 5, Price = 5.95M };

    Given(new TabOpened(testId, testTable, testWaiter))
    .When(x => x.PlaceOrder(new List<OrderedItem> { testFood1, testDrink2 }))
    .Then(new DrinksOrdered(testId, new List<OrderedItem>() { testDrink2 }))
    .AndThen(new FoodOrdered(testId, new List<OrderedItem>() { testFood1 }));
}
```

All three of our new tests fail in the same way: Exception of type 'TabNotOpen' was thrown.

Now that we have tests with events in the given section, we have history. The aggregate plays an important role in turning that event history into a representation of current state. It does so by implementing the ApplyEvent method for each relevant event type. The ApplyEvent method it requires should update the aggregate's state based on the event and its data. Let's fill in the aggregate so we can pass the tests:

```csharp
public class TabAggregate : AggregateRoot
{
    private bool isOpen = false;

    public TabAggregate(IAggregateBus aggregateBus)
        :base(aggregateBus)
    {
        this.AllItemsOrdered = new List<OrderedItem>();
    }

    public int TableNumber { get; private set; }
    public string Waiter { get; private set; }
    public List<OrderedItem> AllItemsOrdered { get; private set; }


    public async Task OpenTab(Guid id, int tableNumber, string waiter)
    {
        await this.PublishAndApplyEventAsync<TabOpened>(
            new TabOpened(id, tableNumber, waiter));
    }

    public async Task PlaceOrder(List<OrderedItem> items)
    {
        if (!this.isOpen)
            throw new TabNotOpen();

        var drinks = items.Where(i => i.IsDrink).ToList();
        if (drinks.Any())
            await this.PublishAndApplyEventAsync(new DrinksOrdered(this.Id, drinks));

        var food = items.Where(i => !i.IsDrink).ToList();
        if (food.Any())
            await this.PublishAndApplyEventAsync(new FoodOrdered(this.Id, food));
    }

    private void ApplyEvent(TabOpened @event)
    {
        this.Id = @event.TabId;
        this.TableNumber = @event.TableNumber;
        this.Waiter = @event.Waiter;
        this.isOpen = true;
    }

    private void ApplyEvent(DrinksOrdered @event)
    {
        this.AllItemsOrdered.AddRange(@event.Items);
    }

    private void ApplyEvent(FoodOrdered @event)
    {
        this.AllItemsOrdered.AddRange(@event.Items);
    }
}
```









## Domain First

We have been able to focus strongly on the domain and its language as we have gone about our development. Along the way, we discovered new failure modes and incorporated those into our model. We didn't have to be concerned with the details of persistence, or use any mock/stub objects to keep our business logic isolated from the environment. And the tests that we have built are really just data, which we could easily use to produce a report or some other document that we can discuss with a domain expert.

While focusing on the domain and domain logic is important, it's not the only thing we must develop in order to have a complete system. In fact, at present our system can only accept/reject commands. We have nothing that we can query for current state. This is what we will be concerned with in the next section.