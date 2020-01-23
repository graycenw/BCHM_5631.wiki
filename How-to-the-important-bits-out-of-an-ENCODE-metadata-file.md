Grab all the FASTQ files for your favorite transcription factor (NRF1) and put them in a new file
'''
grep -e NRF1 metadata.tsv | grep -e fastq > NRF1.tsv
'''

Grab all the important columns for the NRF1 fastq's and put them in a new file (tab separated)
'''
awk -F '\t' '{print $1, $4, $31, $37, $41, $43, $47}' NRF1.tsv > NRF1_selectcolumns.tsv
'''
Make a tab-separated file with just the urls (column 43) for NRF1 fastqs
'''
awk -F '\t' '{print $43}' NRF1_selectcolumns.tsv > NRF1_url.tsv
'''

Check that you did an okay job
'''
less -S NRF1_url.tsv
'''