## The Easiest Way to Parse Our Datasets is Copy-and-Paste
### We write parsers to parse our datasets so you don't have to. 

We provide three [datasets](https://github.com/crimson-unicorn/core/wiki/Datasets) in our experiments, and you can parse them with just a one-liner for each dataset.

- Parse `StreamSpot` dataset: `make youtube && make gmail && make game && make download && make cnn && make attack`
- Parse `Cadets` dataset: `make cadets_prepare && make cadets_train && make cadets_attack`
- Parse `wget` dataset: `make wget_train && make wget_baseline_attack && make wget_interval_attack`

If you actually pay attention, you will see that we make sure we parse each training and testing dataset separately so that when you simply want to parse a subset of data, you can always cherry-pick.

Had enough of our datasets? Use your own and create a parser following a simple [guide](Guidance). 