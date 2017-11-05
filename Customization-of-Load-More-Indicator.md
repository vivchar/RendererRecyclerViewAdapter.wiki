If you need show a custom data in a Load More Indicator you should:
## 1. Extend the LoadMoreItemModel
```
public class CustomLoadMoreModel extends LoadMoreItemModel {

    ...

    public CustomLoadMoreModel (String yourData) {
        ...

        mYourData = yourData;
    }
    
    public String getYourData() {
        return mYourData;
    }
}
```
## 2. Extend the LoadMoreViewHolder
```
public class CustomLoadMoreViewHolder extends LoadMoreViewHolder {

    TextView yourDataTextView

    public CustomLoadMoreViewHolder(View itemView) {
        super(itemView);
        yourDataTextView = itemView.findViewById(R.id.yourId);
    }
}
```
## 3. Extend the LoadMoreViewRenderer or create new one
```
public class CustomLoadMoreViewRenderer extends LoadMoreViewRenderer<CustomLoadMoreItemModel, CustomLoadMoreViewHolder> {
    ...

    @Override
    public void bindView(@NonNull final CustomLoadMoreItemModel model, @NonNull final CustomLoadMoreViewHolder holder) {
        ...
        holder.yourDataTextView.setText(model.getYourData());
    }
}
```

## 4. Replace a old LoadMoreViewRenderer to new
```
    //mRecyclerViewAdapter.registerRenderer(new LoadMoreViewRenderer(...));
    mRecyclerViewAdapter.registerRenderer(new CustomLoadMoreViewRenderer(...));
```
## 5. Set new CustomLoadMoreModel to your adapter before using
```
   ...
   mRecyclerViewAdapter.setLoadMoreModel(new CustomLoadMoreModel(...))
   ...
```
