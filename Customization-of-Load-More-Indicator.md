**Step 1:** Extend the LoadMoreItemModel
```java
public class CustomLoadMoreModel extends LoadMoreItemModel {

	public CustomLoadMoreModel (String yourData) {
		//...
		mYourData = yourData;
	}
    
	public String getYourData() {
		return mYourData;
	}
}
```
**Step 2:** Extend the LoadMoreViewHolder
```java
public class CustomLoadMoreViewHolder extends LoadMoreViewHolder {

	TextView yourDataTextView

	public CustomLoadMoreViewHolder(View itemView) {
		super(itemView);
		yourDataTextView = itemView.findViewById(R.id.yourId);
	}
}
```
**Step 3:** Extend the LoadMoreViewRenderer or create new one
```java
public class CustomLoadMoreViewRenderer extends LoadMoreViewRenderer<CustomLoadMoreItemModel, CustomLoadMoreViewHolder> {
	//...

	@Override
	public void bindView(@NonNull final CustomLoadMoreItemModel model, @NonNull final CustomLoadMoreViewHolder holder) {
		//...
		holder.yourDataTextView.setText(model.getYourData());
	}
}
```

**Step 4:** Replace a old LoadMoreViewRenderer to new
```java
//mRecyclerViewAdapter.registerRenderer(new LoadMoreViewRenderer(...));
mRecyclerViewAdapter.registerRenderer(new CustomLoadMoreViewRenderer(...));
```
**Step 5:** Set new CustomLoadMoreModel to your adapter before using
```
mRecyclerViewAdapter.setLoadMoreModel(new CustomLoadMoreModel(...))
```
