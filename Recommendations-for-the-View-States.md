It is in BETA now. 

The View States are ideal for saving a position of an nested RecyclerView. This ability includes by default when you use the [CompositeViewRenderer](https://github.com/vivchar/RendererRecyclerViewAdapter/blob/master/rendererrecyclerviewadapter/src/main/java/com/github/vivchar/rendererrecyclerviewadapter/CompositeViewRenderer.java). You can override the [the default implementation](https://github.com/vivchar/RendererRecyclerViewAdapter/blob/master/rendererrecyclerviewadapter/src/main/java/com/github/vivchar/rendererrecyclerviewadapter/CompositeViewState.java) of the CompositeViewRenderer if needed.

The default implementation of the ViewRenderer is null, because here is no anything to save when scroll.

I created an example where I use the ViewState for saving a check value. But I am not sure that is a good idea when you use it in dynamic list. But It's fine for static list.
