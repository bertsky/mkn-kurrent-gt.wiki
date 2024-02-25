- We need to downgrade to Calamari 1.x for Calamari 1 models (suitable for ocrd_calamari).
- Kraken-equivalent model topology causes GPU OOM (probably too large).
- Kraken-equivalent input line size prevents convergence.
- Preloading the full PAGE dataset causes OOM.
- On-the-fly parsing of PAGE dataset is extremely inefficient (and slow).
- Therefore, we converted to HDF5 in advance, then can load that on the fly.
- Correct CUDA and Tensorflow installation is critical (lots of crashes along the way).

```sh
#!/bin/bash
# pip install --force-reinstall --no-deps git+https://github.com/calamari-ocr/calamari@calamari/1.0
modelname=${1:-herrnhut-kurrent}
IFS=$'\n'
options=(
    # extra slow learning rate (huge dataset)
    #-r 0.0001
    --output_dir $modelname.cala1
    # handwriting needs deeper and wider nets
    #  '[1,120,0,1 Cr3,13,32 Do0.1,2 Mp2,2 Cr3,13,32 Do0.1,2 Mp2,2 Cr3,9,64 Do0.1,2 Mp2,2 Cr3,9,64 Do0.1,2 S1(1x0)1,3 Lbx200 Do0.1,2 Lbx200 Do.1,2 Lbx200 Do]'
    #--line_height 120
    # this still lacks dropout2d between CNNs, and project/reshape before LSTM!
    #--network 'cnn=32:3x13,pool=2x2,cnn=32:3x13,pool=2x2,cnn=64:3x9,pool=2x2,cnn=64:3x9,lstm=600,dropout=0.1'
    # ->OOM
    # like calamari v2 htr+:
    --line_height 64
    --network 'cnn=8:2x4,cnn=32:2x4,pool=2x4:2x4,cnn=64:3x3,pool=2x1:2x1,lstm=256,dropout=0.5,lstm=256,dropout=0.5,lstm=256,dropout=0.5'
    # augmentation or not?
    --n_augmentations 5
    --num_threads 2
    --batch_size 2
    --display 0.1
    --no_progress_bars
    --early_stopping_nbest 5
    # # training data: all PAGE files,
    # # but filter those without transcription (to avoid repeated error messages)
    # --files $(find train -type l -printf "%H/%l\n" | sed s/xml/jpg/)
    # --validation $(find val -type l -printf "%H/%l\n" | sed s/xml/jpg/)
    # --dataset PAGEXML
    # --validation_dataset PAGEXML
    # --gt_extension .xml
    # --validation_extension .xml
    # more efficient and less RSS: HDF5
    --train_data_on_the_fly
    --files train-calamari*.h5
    --dataset HDF5
    --validation val-calamari*.h5
    --validation_dataset HDF5
)

# TF#50735 workaround?
export CUDA_LAUNCH_BLOCKING=1
calamari-train "${options[@]}"
```
