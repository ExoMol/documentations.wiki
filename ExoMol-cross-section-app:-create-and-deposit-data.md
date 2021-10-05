1. Create a directory  /srv/www/exomol3_data/xsecs/31P-16O
2. On admin create a link to the directory /xsec/31P-16O
3. Create xsec-POPS as csoss sections 
4. Add only /xsec/31P-16O 
5. Add xsec-meta

The ExoCross cross sections (2 column format) must be converted to the 1 column format using [txt2binary3.py](https://github.com/ExoMol/documentations/blob/main/txt2binary3.py):
    
     python txt2binary3.py -t xs1.txt xs2.txt xs3.txt
     
or
     
     python txt2binary3.py -t xs*.txt
     

It requires Python 3, so if you're environment isn't set up for it, then add the following to the end of your ~/.bash_profile and source it:

     
     PATH=$PATH:$HOME/bin:/opt/
     anaconda/anaconda3/bin
     export PATH
     source activate exomol3
     



