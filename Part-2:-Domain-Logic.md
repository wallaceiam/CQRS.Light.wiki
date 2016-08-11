## Our First Command and Event

All scenarios start with the opening of a tab, so we'll start there. First, we define the TabOpened event. It has a unique ID for the tab being opened, the table number the customers are located at, and the waiter(ess) who is serving the table.

```csharp
public class TabOpened
{
    public Guid Id;
    public int TableNumber;
    public string Waiter;
}
```

None of the infrastructure in CQRS.Light requires events to inherit from a particular base class. The only requirement comes from its various event store bindings, which require a **field Id of type Guid**.

The command looks very similar, in this particular case:

```csharp
public class OpenTab
{
    public Guid TabId;
    public int TableNumber;
    public string Waiter;
}
```

Once again, there is no inheritance requirement, but we again require a **field Id of type Guid**, to identify the aggregate the command is aimed at.

On conventions, you may wonder whether we should suffix our command and event type names with Command and Event. The answer is that no, it just creates noise. It turns out that humans are really rather good at knowing if a verb is an imperative ("Cook me a spicy burrito!") or in the past tense ("I cooked you a spicy burrito, but then my chihuahua ate it").