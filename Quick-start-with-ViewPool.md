To use single ViewPool:

```
RecycledViewPool viewPool = new ViewPool();

recyclerView.setRecycledViewPool(viewPool);
adapter.setNestedRecycledViewPool(viewPool);
```

To get more info please read [this article](https://proandroiddev.com/optimizing-nested-recyclerview-a9b7830a4ba7).