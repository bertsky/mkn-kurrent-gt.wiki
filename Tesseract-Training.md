- tesstrain needs line pairs (parallel `*.gt.txt` and `*.png`)
- tesstrain usually creates its own split, we must override
- tesstrain directory assumptions must be overriden
- Tesseract network VGSL dialect is special...

```sh
#!/bin/bash
modelname=${1:-herrnhut-kurrent}
mkdir -p $modelname.tess/
# git clone https://github.com/tesseract-ocr/tesstrain ...
# image extraction needs image file refs in overall METS...
# extract .raw.png / .gt.txt line pairs
ocrd-segment-extract-lines -P output-types '["text"]' -P min-line-length 1 -I REPAIR -O LINES
# make *.box, *.lstmf, all-lstmf, all-gt files via rule for new random split
make -R -C $TESSTRAIN MODEL_NAME=$modelname.tess DATA_DIR=$PWD GROUND_TRUTH_DIR=$PWD/LINES lists unicharset
# overwrite new split with existing (desired/fixed) split
expand_line_pathnames() {
  while read file; do 
    file="$(realpath --relative-to=$PWD "$file")"
    base="${file%.xml}"; base="${base//[ \/(),]/_}"; base=${base%_default}; 
    grep LINES/LINES.*$base $modelname.tess/all-lstmf
  done
}
VALFILES=($(find val -name "*_default.xml" | expand_line_pathnames))
TRAINFILES=($(find train -name "*_default.xml" | expand_line_pathnames))
realpath ${VALFILES[*]} | shuf > $modelname.tess/list.eval
realpath ${TRAINFILES[*]} | shuf > $modelname.tess/list.train
# train Tesseract model from scratch
make -R -C $TESSTRAIN MODEL_NAME=$modelname.tess DATA_DIR=$PWD NET_SPEC='[1,120,0,1 Cr3,13,32 Mp2,2 Cr3,13,32 Mp2,2 Cr3,9,64 Mp2,2 Cr3,9,64 Lfys100 Lfx200 Lrx200 Lfx200 Lrx200 O1c###]' training traineddata DEBUG_INTERVAL=10000 &> $modelname.tess.log
```
