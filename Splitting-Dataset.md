- exclude any files without (non-empty) transcriptions
- randomly split into 90% training / 10% validation
- use symlinks to manifest

```sh
#!/bin/bash

# training data: all PAGE files,
# but filter those without transcription (to avoid repeated error messages)
# and make fixed pre-split

IFS=$'\n'
FILES=( $(find -name "*_default.xml" -exec xmlstarlet sel -N pc=http://schema.primaresearch.org/PAGE/gts/pagecontent/2019-07-15 -t --if '//pc:TextEquiv/pc:Unicode[string-length(text())>1]' -f -n --break {} ";" | shuf) )
NUM=${#FILES[*]}
TRAIN=$(($NUM*9/10))
TRAINFILES=( "${FILES[@]:0:$TRAIN}" )
VALFILES=( "${FILES[@]:$TRAIN}" )
mkdir train val
ln -rst train "${TRAINFILES[@]}"
ln -rst val "${VALFILES[@]}"
echo split at ${#TRAINFILES[*]}/${#VALFILES[*]}
IFS=$' \t\n'
```