`Assert.AreEqual` と `CollectionAssert.AreEqual` を分割する実装。
```c#
public static Action<T, TResult> CreateAreEqual<T, TResult>(Func<T, TResult> target)
{
	if (target == null) throw new ArgumentNullException(nameof(target));
	return (arg, expected) => Assert.AreEqual(expected, target(arg));
}

public static Action<T, IEnumerable<TResult>> CreateCollectionsAreEqual<T, TResult>(Func<T, IEnumerable<TResult>> target)
{
	if (target == null) throw new ArgumentNullException(nameof(target));
	return (arg, expected) => CollectionAssert.AreEqual(expected.AsCollection(), target(arg).AsCollection());
}

static ICollection AsCollection<T>(this IEnumerable<T> source) => source is ICollection c ? c : source?.ToArray();
```
