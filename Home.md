Welcome to the PARTIFLUX wiki!

Subset 
```
cd /code/my_ctsm_code/tools/site_and_regional 
conda activate ctsm_pylib
./subset_data point --lat 50.9626 --lon 13.5651 \
--lon-type 180 \ # explicitly tell CTSM which longitude system you are using
--create-surface \
--uniform-snowpack \
--outdir /glade/derecho/scratch/$USER/partiflux_inputs/ \
--site DE-Tha \
--dompft 8 \
--create-user-mods \
--overwrite
```