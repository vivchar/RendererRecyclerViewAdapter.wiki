## 1. Enable the DiffUtil

```
mRendererRecyclerViewAdapter.enableDiffUtil();
```

## 2. Implement the Equals method and the HashCode method in all your models
```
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
## 3. Just call the setItems method
```
mRendererRecyclerViewAdapter.setItems(yourModelList);
```