# Update flow

The following sequence diagram describes the update flow

![seq-diagram-update-cycle](https://cloud.githubusercontent.com/assets/6777207/16548374/91f58d38-4184-11e6-9df4-7cc3d4e613aa.png)

1. The data source notifies about changes
2. The view controller takes a snapshot of the `[ChatItemProtocol]` from the data source
3. It enqueues the update process.
4. If the queue is idle continue to 5.
5. Dequeue update task
5. Jump to a background queue
6. Decoration of `[ChatItemProtocol]` (see [[Decorator]])
7. Calculation of insertions/deletions
8. Creation (or reuse*) of [[Presenters]]
9. Creation of `ChatCollectionViewLayoutModel` for `ChatCollectionViewLayout` (will come back to the main thread for those items that can't provide its size in the background)
10. Come back to the main thread and update the `UICollectionView` (`reloadData` or `performBatchUpdates`)

(*) A presenter is reused iff the same instance of the [ChatItemProtocol] that it was created with exits in the new collection of chat items and its uid was not mutated
