To retrain the system, create a JSON file containing the wanted configuration and then lunch the training.

## JSON configuration file
To train the system, it is required to a JSON configuration file such this one:

```json
{
  "test_csv": "/home/flavio/datasets/LucasLibrary/peracchi/lucas_dataset_test.csv",
  "train_csv": "/home/flavio/datasets/LucasLibrary/peracchi/lucas_dataset_train.csv",
  "val_csv": "/home/flavio/datasets/LucasLibrary/peracchi/lucas_dataset_val.csv",
  "gps_lat": "GPS_LAT",
  "gps_lon": "GPS_LONG",
  "sep": ",",

  "src": "multi_dem",
  "src_vars": [
    "Band_1",
    "Band_2",
    "Band_3",
    "Band_4",
    "Band_5",
    "Band_6",
    "Band_7",
    "Band_8",
    "Band_9",
    "Band_10",
    "Band_11",
    "Band_12",
    "Band_13",
    "Band_14",
    "Band_15",
    "Band_16",
    "Band_17",
    "Band_18",
    "Band_19",
    "Band_20",
    "Band_21",
    "CATCH_SLOP",
    "TWI",
    "SLOPE_LENG",
    "CN_BASE",
    "VDCN",
    "VALLEY_DEP",
    "SLOPE",
    "DEM"
  ],
  "tgt_vars": [
    "coarse",
    "clay",
    "silt",
    "sand",
    "pH.in.CaCl",
    "pH.in.H2O",
    "OC",
    "CaCO3",
    "N",
    "P",
    "K",
    "CEC"
  ],
  
  "maxf": 64,
  "minf": 32,
  "nlayers": 1,
  "non_linearity": "relu",

  "batch_momentum": 0.2,
  "batch_size": 80,
  "learning_rate": 0.0005751086412393303,
  "loss": "l2",
  "num_workers": 8,
  "use_batchnorm": true,
  "val": "r2",
  "weight_decay": 0.0015482062686671416
}
}
```

The parameters for managing data are:
* **train_csv** / **val_csv** / **test_csv** respectively the train, validation and test CSV files of the dataset
* **src_vars** are the input variables
* **tgt_vars** are the soil variables that you want to estimate

The parameters for configurating the network are:

* **minf** minimum number of filters (e.g. 32)
* **maxf** maximum number of filters (e.g. 64)
* **nlayers** number of layers
* **non_linearity** to specify the non linearity to be used in the model


The parameters for the training routine are:

* **batch_size** for setting the size of the batch
* **learning_rate** is the learning rate
* **weight_decay** for ADAM's weight decay
* **loss** the loss used during training. It can be l1 or l2, which correspond respectively to MAE and MSE without square root
* **val** the metric used for chosing the best model.




## Launch the training
Once the JSON file has been set, it is possible to start the training with the command:

```bash
python train_from_json.py --json <JSON_FILE> --outdir <OUTPUT>
```

To continue the training, add the flag _--resume_from_checkpoint_ followed by the model.