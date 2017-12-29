To create a Simple Item item you should:

## 1. Implement the [ViewModel](https://github.com/vivchar/RendererRecyclerViewAdapter/blob/master/rendererrecyclerviewadapter/src/main/java/com/github/vivchar/rendererrecyclerviewadapter/ViewModel.java) interface
```
public class SimpleModel implements ItemModel {

}
```

## 2. Create your xml item layout
```xml
<LinearLayout ... >
	<TextView android:id = "@+id/title" ... />
	<Button android:id="@+id/button" ... />
</LinearLayout>
```

## 3. Initialize Adapter and register the ViewBinder
```
mRecyclerViewAdapter = new RendererRecyclerViewAdapter();

mRecyclerViewAdapter.registerRenderer(new ViewBinder<>(
	R.layout.item_layout,
	SomeModel.class,
	getContext(),
	(model, finder, payloads) -> finder
		.find(R.id.title, (ViewProvider<TextView>) textView -> { ... })
		.setOnClickListener(R.id.button, v -> { ... })
));
mRecyclerViewAdapter.registerRenderer(...); /* you can use several types of cells */

mRecyclerView = (RecyclerView) findViewById(R.id.recycler_view);
mRecyclerView.setLayoutManager(new LinearLayoutManager(this));
mRecyclerView.setAdapter(mRecyclerViewAdapter);

mRecyclerViewAdapter.setItems(getItems());
mRecyclerViewAdapter.notifyDataSetChanged();

//...
```