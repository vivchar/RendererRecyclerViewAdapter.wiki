**Step 1:** Create the BaseViewModel interface
```java
public interface BaseViewModel extends ViewModel {

	int getID();
}
```
**Step 2:** Replace the interface for all your models
```java
public class YourViewModel implements BaseViewModel {

        /* your code */

        @Override
        public int getID() { /* your code */ }
}
```
**Step 3:** Override `equals` and `hashCode` methods
```java
public class YourViewModel implements BaseViewModel {

        /* your code */

        @Override
        public int getID() { /* your code */ }

        @Override
        public boolean equals(Object object) { /* your implementation */ }

        @Override
        public int hashCode() { /* your implementation */ }
}
```

**Step 4:** Implement your `DiffCallback` class and override the `areItemsTheSame` method
```java
public class YourDiffCallback extends DefaultDiffCallback<BaseItemModel>() {
        
        @Override
        public boolean areItemsTheSame(BaseItemModel oldItem, BaseItemModel newItem) {
                return oldItem.getID() == newItem.getID();
        }
}
```
**Step 4:** Set your `DiffCallback` to adapter
```
adapter.setDiffCallback(new YourDiffCallback());
```
