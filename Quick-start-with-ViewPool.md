To use single ViewPool:

```
RecycledViewPool viewPool = new ViewPool();

recyclerView.setRecycledViewPool(viewPool);
adapter.setNestedRecycledViewPool(viewPool);
```