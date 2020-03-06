**Step 1:** Replace `DiffCallback` to `DefaultDiffCallback`
```diff
 public class YourDiffCallback
-		extends DiffCallback<ViewModel> {
+		extends DefaultDiffCallback<ViewModel> {


-	public boolean areContentsTheSame(ViewModel oldItemPosition, ViewModel newItemPosition) {
-		return oldItemPosition.equals(newItemPosition);
-	}

-	public Object getChangePayload(int oldItemPosition, int newItemPosition) {
-		final ViewModel newItem = mNewItems.get(newItemPosition);
-		final ViewModel oldItem = mOldItems.get(oldItemPosition);
-
+	public Object getChangePayload(ViewModel oldItem, ViewModel newItem) {
		//your code
-		return super.getChangePayload(oldItemPosition, newItemPosition);
+		return super.getChangePayload(oldItem, newItem);
	}
}
```

**Step 2:** If you override `createCompositeViewHolder` method, replace to `createViewHolder`
```diff
-	protected CompositeViewHolder<VF> createCompositeViewHolder(@NonNull final ViewGroup parent) {
+	public CompositeViewHolder<VF> createViewHolder(@NonNull final ViewGroup parent) {
	}
``