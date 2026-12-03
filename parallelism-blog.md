Parallel methods are not deterministic.
We can never know the exact order of operations.

MaxDegreeOfParalellism => limit max number of available threads for operation to perform

MaxDegreeOfParalellism vs Semaphore

Achieve atomocity:
- Concurent / Immutable collections
- Locks (thread synchronization mechanisms)
- pure functions
- immutable objects (records)



In C#, a pure function is a method whose output is determined solely by its input parameters and causes zero observable side effects. It operates exactly like a deterministic mathematical function (f(x) = y).Core CharacteristicsDeterministic: Passing the exact same inputs always yields the exact same output.No Side Effects: It does not read or modify any state outside its own local scope.No I/O Operations: It cannot read from files, call databases, log to consoles, or make HTTP requests.Pure vs. Impure Code Examples❌ Impure ExampleThe following method depends on an external field (_taxRate) and modifies an external list (_history). It is unpredictable and violates purity.csharppublic class InvoiceService
{
    private decimal _taxRate = 0.20m;
    private List<decimal> _history = new();

    public decimal CalculateTotal(decimal subtotal)
    {
        // Impure: depends on the external field _taxRate
        decimal total = subtotal * (1 + _taxRate);

        // Impure side effect: mutates an external collection
        _history.Add(total);

        return total;
    }
}
Use code with caution.Pure ExampleBy using the static keyword and forcing all parameters to be explicitly provided, the logic becomes entirely self-contained.csharppublic static class InvoiceCalculator
{
    // Pure: depends only on arguments, does not touch external state
    public static decimal CalculateTotal(decimal subtotal, decimal taxRate)
    {
        return subtotal * (1 + taxRate);
    }
}
Use code with caution.Key Rules for Purity in C#Make methods static: Marking a method as static ensures it cannot access instance properties or fields.Avoid external state: Do not access DateTime.Now, Guid.NewGuid(), or random number generators inside the function.Keep inputs immutable: Do not modify property values of objects passed as arguments. Use C# records or IReadOnlyList<T> to enforce immutability.Local mutation is fine: A pure function can internally change its own local variables (such as a loop counter) because those mutations never leak outside the function.Technical AdvantagesTrivial Unit Testing: You do not need to create mocks, stubs, or complex test setups.Thread Safety: Because pure functions do not write to shared memory, they are inherently safe to run concurrently in parallel loops.Safe Optimization: The output of a slow pure function can safely be stored in memory and reused via memoization.C# Language Features Supporting PurityWhile C# does not strictly enforce purity with a built-in compiler keyword (the legacy [Pure] attribute from Code Contracts is practically obsolete and un-enforced), several ecosystem features make managing purity easier:LINQ: Most LINQ expressions (like .Select, .Where) behave as pure functions that return new collections instead of modifying the source data.Records: public record Person(string Name, int Age); provides out-of-the-box data immutability, making parameter handling much safer.Readonly Collections: Using IReadOnlyCollection<T> prevents internal data modification