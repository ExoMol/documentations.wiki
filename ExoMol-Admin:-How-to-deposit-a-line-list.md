
1. Goto http://exomol.com/admin/
2. Add data collection 
3. /srv/www/exomol3_data 
4. data links, full links starting from /db/H2O/...., local file and description 
5. add data collection, ad source, select and copy links to the right panel 
6. Spectr. model, need markup - readme 
7. see local_settings in exomol3 for accessing 
8. mysql -u exomol3_user -p exomol3 
9. Xk_:9z6Nn
10. insert into data_link (url, description, local_file) values ('/db/H2O/1H2-17O/HotWat17/
    1H2-17O__HotWat17__03000-
    04000.trans.bz2', 'HotWat17 (1H)2(17O) line list transitions: 03000-04000 cm-1', 1);


Create a model 
1. Copy input files to the line list folder (on arion), e.g. /srv/www/exomol3_data/NaH/23Na-1H/Rivlin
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
