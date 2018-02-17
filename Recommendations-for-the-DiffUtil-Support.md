**Step 1:** Create the BaseItemModel interface
```java
public interface BaseItemModel extends ItemModel {
	int getID();
        boolean equals(Object o);
}
```
**Step 2:** Replace the interface for all your models
```java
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
**Step 3:** Implement the DiffCallback class
```java
public class MyDiffCallback extends DiffCallback<BaseItemModel>() {
        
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
**Step 4:** Add the second argument to the setItems method
```
mRecyclerViewAdapter.setDiffCallback(new MyDiffCallback());
```
