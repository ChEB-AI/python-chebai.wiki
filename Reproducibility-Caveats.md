To ensure reproducibility of the results and experiments, we take certain measure:

Exactly reproducibility down to the last decimals depends on several factors 

- Data version : for this we use `--data.chebi_version=<version_number>`, to set the version of the ChEBI we have to see 

- Data splits: so that everyone has reproduce the exact sample train-val-test splits of the dataset, we have set the seed 42 in code which perform splits as default , this can be changed by using `--data.dynamic_data_split_seed=<seed>`

- Model weights initialization: this handled by lightning `--seed_everything` which set to seed 0 by default, hence model weights will be initialized excatly same weights 

- Model training: 

- Precision: 

- Hardware 
 