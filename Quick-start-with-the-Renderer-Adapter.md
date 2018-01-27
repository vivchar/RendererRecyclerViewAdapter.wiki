To use the RendereRecyclerViewAdapter you should:

## 1. Initialize the [RendererRecyclerViewAdapter](https://github.com/vivchar/RendererRecyclerViewAdapter/blob/master/rendererrecyclerviewadapter/src/main/java/com/github/vivchar/rendererrecyclerviewadapter/RendererRecyclerViewAdapter.java)
```
public class SomeActivity extends AppCompatActivity {

	private RendererRecyclerViewAdapter mRecyclerViewAdapter;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
                ...

		mRecyclerViewAdapter = new RendererRecyclerViewAdapter(getContext());

                ...
	}
}
```
## 2. Create a [ViewRenderer](https://github.com/vivchar/RendererRecyclerViewAdapter/wiki/Quick-start-with-Simple-Items) or a [CompositeViewRenderer](https://github.com/vivchar/RendererRecyclerViewAdapter/wiki/Quick-start-with-Composite-Items)

## 3. Register your ViewRenderer
```
public class SomeActivity extends AppCompatActivity {

	@Override
	protected void onCreate(Bundle savedInstanceState) {
                ...

		mRecyclerViewAdapter.registerRenderer(new AnyViewRenderer());

                ...
	}
}
```

## 4. Set a data to the Renderer Adapter
```
public class SomeActivity extends AppCompatActivity {

	@Override
	protected void onCreate(Bundle savedInstanceState) {
                ...

		mRecyclerViewAdapter.setItems(getItems());
		mRecyclerViewAdapter.notifyDataSetChanged();

                ...
	}
}
```