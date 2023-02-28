The model decribed in the paper can be used to predict the soil variables:

## Prediction
It is possible to predict all variables at once. To do so, use the model in the folder _models/multi\_dem_:

```bash
python Experiment.py --test --checkpoint models/multi_dem/checkpoints/r2.ckpt --test_csv <PATH_TO_CSV>
```

Please replace <PATH_TO_CSV> with the path of the CSV file containing the test samples.