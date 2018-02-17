**Step 1:** Register the LoadMoreViewRenderer in your adapter
```java
    ...
    mRecyclerViewAdapter.registerRenderer(new LoadMoreViewRenderer(R.layout.your_load_more_layout, this));
    ...
```

**Step 2:** Create an EndlessScrollListener or use any other
for example: https://stackoverflow.com/a/29893272/4894238

**Step 3:** Add call of the showLoadMore method
```java
   mRecyclerView.addOnScrollListener(new EndlessScrollListener() {
      @Override
      public void onLoadMore(final int page, final int totalItemsCount) {
          mRecyclerViewAdapter.showLoadMore();
          //send request to a server
      }
   });
```
**Note:** If you need you can manually hide the Load More Indicator:
```java
    ...
    mRecyclerViewAdapter.hideLoadMore();
    ...
```

**Step 4:** When a response will be received just call the setItems
The Load More Indicator will be hidden automatically
```java
    ...
    public void updateList(List<ItemModel> list) {
        mRecyclerViewAdapter.setItems(list);
    }
    ...
```