Here is only recomendations:
1. Create the `BaseItemModel` interface:
```
public interface BaseItemModel extends ItemModel {
        int getID();
        boolean equals(Object o);
}
```
2. Replace the interface for all your models:
```
public class SimpleModel implements BaseItemModel {

        ...

        @Override
        public int getID() {
                ...
        }

        @Override
        public boolean equals(Object o) {
                ...
        }
}
```
3. Implement the `DiffCallback` class:
```
public class DiffCallback extends RendererRecyclerViewAdapter.DiffCallback<BaseItemModel>() {
        
        @Override
        public boolean areItemsTheSame(BaseItemModel oldItem, BaseItemModel newItem) {
                return oldItem.getID() == newItem.getID();
        }

        @Override
        public boolean areContentsTheSame(BaseItemModel oldItem, BaseItemModel newItem) {
                return oldItem.equals(newItem);
        }
}
```

4. Add the second argument to the `setItems` method:
```
...
mRecyclerViewAdapter.setItems(list, new DiffCallback());
...

```
