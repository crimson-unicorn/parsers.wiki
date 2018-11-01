## Parsing Raw Datasets
### It's easy to run our simple command to parse our experiment datasets. You can also write your own parser for your own datasets.

Unicorn parses each set of data into a single graph, but the graph consists of two parts, a base and a streaming component.
Unicorn uses the base graph (of any arbitrary size) to initialize its graph sketch, and then streams the rest of the graph (from the streaming component) to the base graph. Therefore, you will see a `base` file and a `stream` file for each graph, both of which are *edge list* files.

Now, you can either [run our parsers](wiki/Parsers) for our experiments, or see our [guidance](Guidance) to write your own parser. You can download our datasets [here](https://github.com/crimson-unicorn/core/wiki/Datasets).