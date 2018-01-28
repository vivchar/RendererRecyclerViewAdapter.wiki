**To change `LayoutManager` extend `CompositeViewBinder` and `override the `createLayoutManager()` method:**
```java
public class YourCompositeViewBinder extends CompositeViewBinder<YourCompositeModel> {
    //...
    @Override
    protected RecyclerView.LayoutManager createLayoutManager() {
        return new AnyLayoutManager();
    }
}
```

**To set custom `RendererRecyclerViewAdapter` extend `CompositeViewBinder` and override `createAdapter` method:**
```java
public class YourCompositeViewBinder extends CompositeViewBinder<YourCompositeModel> {
    //...
    @Override
    protected RendererRecyclerViewAdapter createAdapter() {
        return new AnyExtendedAdapter();
    }
}
```

**To add any `ItemDecoration` extend `CompositeViewBinder` and override `createItemDecorations()` method:**
```java
public class YourCompositeViewBinder extends CompositeViewBinder<YourCompositeModel> {
    //...
    @Override
    protected List<? extends RecyclerView.ItemDecoration> createItemDecorations() {
        return Collections.singletonList(new AnyItemDecoration());
    }
}
```