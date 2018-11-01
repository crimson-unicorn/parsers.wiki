## Parsing is Always Boring. Here is a Quick Guide to Get Your Started.
### Make sure you follow the right format, and then *that's it*.

Parsing could be difficult if your dataset is noisy, dirty, and messy. We will let you handle your own mess, but we promise that nothing will go wrong if you follow the simple format below.

Your parser should create two files, a `base` graph file, and a `stream` file that could stream more edges to the base graph. Both files should be in the *edge list* format with one line representing a single edge. There is only a slight **difference** between the two. Just be careful.

- For `base`:
`<Source Node ID> <Destination Node ID> <Source Node Label>:<Destination Node Label>:<Edge Label>:<Timestamp>`
- For `stream`:
`<Source Node ID> <Destination Node ID> <Source Node Label>:<Destination Node Label>:<Edge Label>:<New Source Node>:<New Destination Node>:<Timestamp>`

If you look carefully, you will see that in `stream` we have two more tokens:
- `<New Source Node>`: a `boolean` value showing whether the source node has been seen in `base` file (`0`) or not (`1`).
- `<New Destination Node>`: a `boolean` value showing whether the destination node has been seen in `base` file (`0`) or not (`1`).

You can always have multiple `label`s associated to a single node. All you need to do is to *hash* them into a single value during parsing. Check out the [hash function](https://github.com/crimson-unicorn/parsers/blob/5f231af6404b70252401dd10937470ead4c269f8/camflow/prepare.py#L35) that we use in our parser file.