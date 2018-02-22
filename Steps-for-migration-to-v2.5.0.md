**Step 1:** Replace ItemMode to ViewModel in your models
```diff
-import com.github.vivchar.rendererrecyclerviewadapter.ItemModel;
+import com.github.vivchar.rendererrecyclerviewadapter.ViewModel;

public class YourModel
-		implements ItemModel {
+		implements ViewModel {

-	private static final int TYPE = 123;

-	public int getType() {
-		return TYPE;
-	}

	/* other methods */
}
```

**Step 2:** Replace the first argument in your ViewRenderers, and remove the Context argument
```diff
public class YourViewRenderer extends ViewRenderer<YourViewModel, YoutViewHolder> {

-	public StartStreamButtonViewRenderer(Context context) {
-		super(YourViewModel.TYPE, context);
+	public StartStreamButtonViewRenderer() {
+		super(YourViewModel.class);
	}

	/* other methods */
}
```

**Step 3:** Reimport of your DiffCallback
```diff
-import com.github.vivchar.rendererrecyclerviewadapter.RendererRecyclerViewAdapter;
+import com.github.vivchar.rendererrecyclerviewadapter.DiffCallback;

public class YourDiffCallback
-		extends RendererRecyclerViewAdapter.DiffCallback<YourViewModel> {
+		extends DiffCallback<YourViewModel> {

	/* other methods */
}
```

**Step 4:** Change the ViewHolder import of your ViewHolders
```diff
+import com.github.vivchar.rendererrecyclerviewadapter.ViewHolder;

public class YourViewHolder
-		extends RecyclerView.ViewHolder  {
+		extends ViewHolder {

	/* other methods */
}
```

**Step 5:** Start using the ViewBinder instead of ViewRender