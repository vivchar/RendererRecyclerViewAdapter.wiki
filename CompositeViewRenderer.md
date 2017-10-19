To create a nested RecyclerView item you should:

1. Use the [DefaultCompositeItemModel](https://github.com/vivchar/RendererRecyclerViewAdapter/blob/master/rendererrecyclerviewadapter/src/main/java/com/github/vivchar/rendererrecyclerviewadapter/DefaultCompositeItemModel.java) class or to extend the [CompositeViewRenderer](https://github.com/vivchar/RendererRecyclerViewAdapter/blob/master/rendererrecyclerviewadapter/src/main/java/com/github/vivchar/rendererrecyclerviewadapter/CompositeViewRenderer.java) class


```
public class RecyclerViewModel extends DefaultCompositeItemModel {

	public static final int TYPE = 654323;

	public RecyclerViewModel(@NonNull final List<ItemModel> items) {
		super(TYPE, items);
	}
}
```

2. Extend the [CompositeViewHolder](https://github.com/vivchar/RendererRecyclerViewAdapter/blob/master/rendererrecyclerviewadapter/src/main/java/com/github/vivchar/rendererrecyclerviewadapter/CompositeViewHolder.java)
```

