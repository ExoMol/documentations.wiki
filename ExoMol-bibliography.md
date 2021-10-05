### Deposit on the linux server 

     
     source /mnt/data/exomol/exomol-env/bin/activate
     cd /mnt/data/exomol/exomol3/res
     
To test:
     
     python upload_bibliography.py --encoding utf8 H2CO.bib H2CO
     
To deposit 
     
     python upload_bibliography.py -u --encoding utf8 H2CO.bib H2CO
     

     
  