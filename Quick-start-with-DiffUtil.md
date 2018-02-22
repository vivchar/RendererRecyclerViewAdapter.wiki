**Step 1:** Enable the DiffUtil

```java
mRendererRecyclerViewAdapter.enableDiffUtil();
```

**Step 2:** Override Equals and HashCode methods in all your models
```java
public class SimpleModel implements ItemModel {
        ...

	public boolean equals(final Object o) {
		...
	}

	public int hashCode() {
		...
	}
}
```
**Step 3:** Just call the setItems method
```java
mRendererRecyclerViewAdapter.setItems(yourModelList);
```