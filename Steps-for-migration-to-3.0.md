**Step 1:** If you use protected methods of `DiffCallback`, please replace `DiffCallback` to `DefaultDiffCallback`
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