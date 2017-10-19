## How to change a [LayoutManager](https://developer.android.com/reference/android/support/v7/widget/RecyclerView.LayoutManager.html) 
override the `createLayoutManager()` method:
```
public class RecyclerViewRenderer extends CompositeViewRenderer<RecyclerViewModel, RecyclerViewHolder> {

        ...

	@Override
	protected RecyclerView.LayoutManager createLayoutManager() {
		return new AnyLayoutManager();
	}
}
```

## How to set an extended [RendererRecyclerViewAdapter](https://github.com/vivchar/RendererRecyclerViewAdapter/blob/master/rendererrecyclerviewadapter/src/main/java/com/github/vivchar/rendererrecyclerviewadapter/RendererRecyclerViewAdapter.java)
override the `createAdapter()` method:
```
public class RecyclerViewRenderer extends CompositeViewRenderer<RecyclerViewModel, RecyclerViewHolder> {

        ...

	@Override
	protected RendererRecyclerViewAdapter createAdapter() {
		return new AnyExtendedAdapter();
	}
}
```

## How to add any [ItemDecoration](https://developer.android.com/reference/android/support/v7/widget/RecyclerView.ItemDecoration.html)
override the `createItemDecorations()` method:
```
public class RecyclerViewRenderer extends CompositeViewRenderer<RecyclerViewModel, RecyclerViewHolder> {

        ...

	@Override
	protected List<? extends RecyclerView.ItemDecoration> createItemDecorations() {
		return Collections.singletonList(new AnyItemDecoration());
	}
}
```

## How to change the default bindView method
override the `bindView` method
```
public class RecyclerViewRenderer extends CompositeViewRenderer<RecyclerViewModel, RecyclerViewHolder> {

        ...

	@Override
	public void bindView(RecyclerViewModel model, RecyclerViewHolder holder) {

		...

                holder.adapter.setItems(model.getItems(), new AnyDiffCallback());
	}
}
```
