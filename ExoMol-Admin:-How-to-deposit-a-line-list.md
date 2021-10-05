### Exomol admin

1. Goto http://exomol.com/admin/
2. Add links, full links starting from /db/H2O/...., local file and description 
3. Add data collection, add source, select and copy links to the panel on the right-hand side
4. Spectroscopic model
5. Automatically processing links:
     
     insert into data_link (url, description, local_file) values ('/db/H2O/1H2-17O/HotWat17/1H2-17O__HotWat17__03000- 04000.trans.bz2', 'HotWat17 (1H)2(17O) line list transitions: 03000-04000 cm-1', 1);
     


### Deposit a spectroscopic model
1. Copy input files to the line list folder (on exo-web), e.g. /srv/www/exomol3_data/NaH/23Na-1H/Rivlin
2. Rename inp-file according with ExoMol convention, e.g. 23Na-1H__Rivlin__Level_X-X.inp
3. At http://exomol.com/admin/,  section DATA->Links:
   - Add links to all input files, and specify it in the form:
   /db//NaH/23Na-1H/Rivlin/23Na-1H__Rivlin__Level_X-X.inp
   - Add a description;
   - Click "local file" (important!)
4. Go to Spectroscopic models
   -> Add Spectroscopic models
   -> Chose the isotopologue
   -> Choose the dataset
   -> select and copy across the links 
   -> Choose and add sources
   -> Provide a description
   -> Save 
