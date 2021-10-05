
/srv/www/exomol3/res/

There is a script `/srv/www/exomol3/res/make_manifest.py` which makes `themanifestfile `for each of the datasets – this provides a list of all the files in a dataset so that people can automatically download them all using `curl `or `wget`.

You can run it on a single dataset:
     
     python make_manifest.py 12C2-1H4 MaYTY
     

or 
     
    update allmanifests:
     
    python make_manifest.py all
    

You need to be using the exomol3 virtual environment, so check that

     
     PATH=$PATH:$HOME/bin:/opt/anaconda/anaconda3/bin
     export PATH
     source activate exomol3
     

is in your `~/.bash_profile`

> IMPORTANT POINT: please don't leave any files in the exomol3_data/ directory (or its subdirectories) that aren't directly part of the
> datasets: there are currently various log files, scripts, temporary files, etc. in these directories: e.g. 
> /srv/www/exomol3_data/C2H4/12C2-1H4/MaYTY/do-rsync-hpc
> /srv/www/exomol3_data/C2H4/12C2-1H4/MaYTY/01.tmp
> and they will show up in themanifest(unless explicitly removed) and, more importantly, are accessible for download by HTTP from the outside
> world, which is a security risk (they may contain information about the server configuration).
