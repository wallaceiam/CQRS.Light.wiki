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
    public Guid Id;
    public int TableNumber;
    public string Waiter;
}
```