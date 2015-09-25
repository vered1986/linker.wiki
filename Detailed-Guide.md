# How to use **LinKeR**?

## Defining a target relation
Define the target lexical inference relation of your interest. For example, the "is a" relation, as in _"Apple is a company"_, _"Barack Obama is a president"_, and _"cat is an animal"_. You can also define a general lexical inference relation, that includes examples as _"car &rarr; wheel"_, _"London &rarr; England"_ etc. The only requirements are that the relation is consistent (if _"London &rarr; England"_, then _"Paris &rarr; France"_) and transitive (if _"London &rarr; England"_ and _"England &rarr; Europe"_, then _"London &rarr; Europe"_).

The relation is defined by creating a training set of positive and negative examples, e.g. _(cat, animal, True)_ and _(dog, fruit, False)_. See [datasets](https://github.com/vered1986/linker/tree/master/datasets) for examples of datasets.

## Choosing the resources
You should choose which resources you want to include. Different resources contain different lexical knowledge. 
[WordNet](wordnetweb.princeton.edu) contains accurate lexical relations between common nouns (e.g. _"cat &rarr; animal"_), but it lacks knowledge about proper-names, (e.g. _"Lady Gaga &rarr; singer"_) and recent terminology (e.g. _"Facebook &rarr; social network"_). It is recommended to include WordNet in every setting, but if proper-names and recent terminology are common, use other resources as well.

Get the pre-processed resource files for WordNet from [Resources/WordNet](https://github.com/vered1986/linker/tree/master/resources/wordnet). The resource files for [Wikidata](wikidata.org), [DBPedia](dbpedia.org) and [Yago](www.mpi-inf.mpg.de/departments/databases-and-information-systems/research/yago-naga/yago/) could be downloaded from [here](https://drive.google.com/folderview?id=0B0kBcFEBhcbhXzhJY1c4Z2pFSHM&usp=sharing).

### Using additional resources
You can use any other resource that provides relations between entities. To use another resource:
- Create a triplets file in which every line is in the following format:
```
[left_object] [right_object] [resource_property]
```
For example:
```
[cat] [animal] [WordNet_hypernym]
```

- Use the script "create_resource.py" to create the resource files. Use the -h or --help option for information.

Using large resources requires sufficient memory.

## Training the system
### Searching for paths
In the first phase, the system needs to search for paths connecting each term pair in the dataset. Apply the search using `search.py` for each resource and each dataset, for example:
```
python search.py test/dataset_name/train_label resources/wordnetMatrix.mm.tmp.npz resources/wordnetEntities.txt resources/wordnetProperties.txt resources/wordnet-l2r.txt 5 True True test/dataset_name/wordnet_train_nodes.txt test/dataset_name/wordnet_train_path
```

See `search.py -h` for more details on the arguments.
Each search outputs a file with the paths connecting each term-pair in the dataset. 

### Learning the parameters
During the training phase, the system learns which of the resource relations are indicative of the target relation (e.g. _occupation_ in Wikidata is indicative of the _is a_ relation, connecting pairs such as _Lady Gaga_ and _singer_ or _Barack Obama_ and _president_).

The training receives as input the paths file of the train set (for training), validation set (for parameter tuning) and test set (for evaluation). If you want to unite path results file from different resources (for the same dataset), use the script `unite_results.py` and provide it the files you want to merge and the output file name (last argument).

To train the system -- i.e. learn which properties are indicative of your target relation, use `eval_hard.py` and provide it the dataset directory (that contains the training, validation and test sets, and their path files). 
This script trains the system with various objective functions (&beta; values for the F<sub>&beta;</sub> measure).
The output of this phase is a bunch of whitelist files, containing the indicative properties, and evaluation results for each different &beta; value. Choose which &beta; value performs best for you (according to the requested recall-precision trade-off), and pick the respective whitelist. 

## Using LinKeR for inference
Use the script `inference.py` to predict the labels of unseen term-pairs. Provide it with the resources, the pre-trained whitelist and other arguments (see `inference.py -h` for help). The mentioned script receives as input a dataset of unseen term-pairs and outputs their predicted labels (and paths, for positive pairs). It is not as optimized as the rest of the code so it might perform a bit slowly. Alternatively, you can load the resources and then apply the search and classification to a single pair of terms on demand, by implementing code similar to `inference.py` (notice that loading a resource is time consuming, so only do it once at the beginning of the execution).