I recommend trying [ViewBinder](https://github.com/vivchar/RendererRecyclerViewAdapter/wiki/Quick-start-with-View-Binder) instead of ViewRenderer.



To create a Simple Item item you should:

## 1. Implement the [ViewModel](https://github.com/vivchar/RendererRecyclerViewAdapter/blob/master/rendererrecyclerviewadapter/src/main/java/com/github/vivchar/rendererrecyclerviewadapter/ViewModel.java) interface
```
public class SimpleModel implements ItemModel {

}
```

## 2. Extend the [ViewHolder](https://github.com/vivchar/RendererRecyclerViewAdapter/blob/master/rendererrecyclerviewadapter/src/main/java/com/github/vivchar/rendererrecyclerviewadapter/ViewHolder.java) class
```
public class SimpleViewHolder extends ViewHolder {

	public TextView mName;

	public SimpleViewHolder(View itemView) {
		super(itemView);
		mName = (TextView) itemView.findViewById(R.id.name);
	}
}
```

## 3. Extend the [ViewRenderer](https://github.com/vivchar/RendererRecyclerViewAdapter/blob/master/rendererrecyclerviewadapter/src/main/java/com/github/vivchar/rendererrecyclerviewadapter/ViewRenderer.java) class
```
public class SimpleViewRenderer extends ViewRenderer<SimpleModel, SimpleViewHolder> {

	public CategoryViewRenderer(Class<RectViewModel> type, Context context) {
		super(type, context);
	}

	@Override
	public void bindView(SimpleModel model, SimpleViewHolder holder) {
		holder.mName.setText(model.getName());
	}

	@Override
	public SimpleViewHolder createViewHolder(ViewGroup parent) {
		return new SimpleViewHolder(inflate(R.layout.simple_item, parent));
	}
}
```

## 4. Create an instance of your ViewRenderer
```
ViewRenderer simpleRenderer = new SimpleViewRenderer(this);
```

## 5. Register your ViewRenderer in main adapter
```
mRecyclerViewAdapter = new RendererRecyclerViewAdapter();
mRecyclerViewAdapter.registerRenderer(simpleRenderer);
```
Also you can register other your items:
```
mRecyclerViewAdapter.registerRenderer(simpleRenderer);
mRecyclerViewAdapter.registerRenderer(simpleRenderer2);
mRecyclerViewAdapter.registerRenderer(simpleRenderer3);
...
```

