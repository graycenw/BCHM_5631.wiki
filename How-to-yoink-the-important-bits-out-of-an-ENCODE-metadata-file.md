## Instructions for yoinking
Grab all the FASTQ files for your favorite transcription factor (NRF1) and put them in a new file
```
grep -e NRF1 metadata.tsv | grep -e fastq > NRF1.tsv
```
Grab all the important columns for the NRF1 FASTQs and put them in a new file (tab-separated)
```
awk -F '\t' '{print $1, $4, $31, $37, $41, $43, $47}' NRF1.tsv > NRF1_selectcolumns.tsv
```
Make a tab-separated file with just the urls (column 43) for NRF1 FASTQs
```
awk -F '\t' '{print $43}' NRF1_selectcolumns.tsv > NRF1_url.tsv
```
Check that you did an okay job
```
less -S NRF1_url.tsv
```

## Ultimate result: FASTQ urls for NRF1
```
https://www.encodeproject.org/files/ENCFF002DPA/@@download/ENCFF002DPA.fastq.gz
https://www.encodeproject.org/files/ENCFF002DPF/@@download/ENCFF002DPF.fastq.gz
https://www.encodeproject.org/files/ENCFF002EFX/@@download/ENCFF002EFX.fastq.gz
https://www.encodeproject.org/files/ENCFF002EFZ/@@download/ENCFF002EFZ.fastq.gz
https://www.encodeproject.org/files/ENCFF002DPB/@@download/ENCFF002DPB.fastq.gz
https://www.encodeproject.org/files/ENCFF002DPD/@@download/ENCFF002DPD.fastq.gz
https://www.encodeproject.org/files/ENCFF002DUE/@@download/ENCFF002DUE.fastq.gz
https://www.encodeproject.org/files/ENCFF002EGB/@@download/ENCFF002EGB.fastq.gz
```