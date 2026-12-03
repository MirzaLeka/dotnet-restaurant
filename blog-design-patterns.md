# Design Patterns

Suppose we have three different database tables:
- Apples
- Bananas
- Oranges

<img>

And we need to fetch data from each. How would we do that?
Do we create a unique API for each?

<img>

This would work, but wouldn't scale well. If we had 100s of options, we would need to create 100 endpoints.

A better approach would be to wrap all items in a single class. We can call that class a Fruit.

<img>

Now, all we need is one endpoint that retrieves a different fruit based on the variant the client provides.

<img>

### Let's implement this
We'll start by creating three classes for each fruit variant:

```cs
public class Apple {
  public int ID { get; set; }
  public string Variant { get; set; }
}

public class Banana {
  public int ID { get; set; }
  public string Variant { get; set; }
}

public class Orange {
  public int ID { get; set; }
  public string Variant { get; set; }
}
```

Then we create a Fruit class:

```cs
public record Fruit {
  public int ID { get; set; }
  public string FruitVariant { get; set; }
}
```

Let's expand the Fruit class with three methods that map each item into a Fruit:

```cs
public record Fruit {
  public int ID { get; set; }
  public string FruitVariant { get; set; }

  public static Fruit ToFruit(Apple ap) {
     return new Fruit {
       ID = ap.ID,
       FruitVariant = ap.Variant
     };
  }

  public static Fruit ToFruit(Banana ba) {
     return new Fruit {
       ID = ba.ID,
       FruitVariant = ba.Variant
     };
  }

  public static Fruit ToFruit(Orange or) {
     return new Fruit {
       ID = or.ID,
       FruitVariant = or.Variant
     };
  }
}
```

Here, we're making use of the [method-overloading](https://www.geeksforgeeks.org/java/method-overloading-in-java/) rule to reuse the same `ToFruit()` method for different signatures (classes).

The `ToFruit()` method acts as the static Adapter pattern, a structural design pattern that allows collaboration between objects with incompatible interfaces.

Lastly, we just need to set up the control flow:

```cs
public static class FruitFactory
{
    public static Fruit GetFruitByVariant(int ID, string variant)
    {

    if (variant == "apple") {
        var apple = DBContext.GetAppleByID(ID);
        return Fruit.ToFruit(apple); // maps Apple to Fruit
    }
    if (variant == "banana") {
        var banana = DBContext.GetBananaByID(ID);
        return Fruit.ToFruit(banana); // maps Banana to Fruit
    }

    if (variant == "orange") {
        var orange = DBContext.GetOrangeByID(ID);
        return Fruit.ToFruit(orange); // maps Orange to Fruit
    }

    throw new ArgumentException($"Unknown variant: {variant}");
    }
}

```

## alternative

```cs
// Product side stays the same (Fruit, Apple, Banana, Orange)

// Creator: declares the factory method
public abstract class FruitCreator {
    public abstract Fruit CreateFruit(int id);
}

// ConcreteCreators: each owns exactly one variant
public class AppleCreator : FruitCreator {
    public override Fruit CreateFruit(int id) =>
        Fruit.ToFruit(DBContext.GetAppleByID(id));
}

public class BananaCreator : FruitCreator {
    public override Fruit CreateFruit(int id) =>
        Fruit.ToFruit(DBContext.GetBananaByID(id));
}

public class OrangeCreator : FruitCreator {
    public override Fruit CreateFruit(int id) =>
        Fruit.ToFruit(DBContext.GetOrangeByID(id));
}
```

```cs
public static class FruitFactory {
  private static readonly Dictionary<string, FruitCreator> _creators = new() {
    ["apple"]  = new AppleCreator(),
    ["banana"] = new BananaCreator(),
    ["orange"] = new OrangeCreator(),
  };

  public static Fruit GetFruitByVariant(int id, string variant) {
    if (!_creators.TryGetValue(variant, out var creator))
      throw new ArgumentException($"Unknown variant: {variant}");

    return creator.CreateFruit(id);
  }
}
```

Why this is Strategy now: _creators holds interchangeable objects that all implement the same FruitCreator contract, GetFruitByVariant acts as the context, and it invokes the behavior polymorphically (creator.CreateFruit(id)) instead of branching per concrete type. Swapping which strategy runs is just a dictionary lookup — no conditional logic tied to type at all.

### Test:

```cs
var item = GetFruitByVariant(53, "banana");
Console.WriteLine(item); // Fruit { ID = 53, FruitVariant = Red Banana }

var item = GetFruitByVariant(1, "apple");
Console.WriteLine(item); // Fruit { ID = 1, FruitVariant = Fuji }

var item = GetFruitByVariant(47, "orange");
Console.WriteLine(item); // Fruit { ID = 47, FruitVariant = Tangerine }
```

This is great, but it has one fatal flow. If we were to add new fruit type, we'd once again repeat with another if block:

```cs
  if (variant == "new fruit") {
    var newFruit = DBContext.NewFruitByID(ID);
    return Fruit.ToFruit(newFruit); // maps newFruit to Fruit
  }
```

This violates the **Open-Closed** priniciple. To improve, we'll apply the Strategy pattern.
We'll create a Dictionary that stores all variants pulls an item based on the variant.

```cs
private static readonly Dictionary<string, Func<int, Fruit>> _fetchers = new()
// fruit variant, callback method that returns that variant
```

### Final implementation

```cs
public static class FruitFactory {
  private static readonly Dictionary<string, Func<int, Fruit>> _fetchers = new() {
    ["apple"]  = id => Fruit.ToFruit(DBContext.GetAppleByID(id)),
    ["banana"] = id => Fruit.ToFruit(DBContext.GetBananaByID(id)),
    ["orange"] = id => Fruit.ToFruit(DBContext.GetOrangeByID(id)),
  };

  public static Fruit GetFruitByVariant(int id, string variant) {
    if (!_fetchers.TryGetValue(variant, out var fetch))
      throw new ArgumentException($"Unknown variant: {variant}");

    return fetch(id);
  }
}
```

Adding "new fruit" now means adding one line to the dictionary. No method body changes.
With this, the `GetFruitByVariant()` method is closed for modification but open for extension.

## References

* Adaptern pattern
* Factory pattern
* Strategy pattern
* Open-Closed principle
