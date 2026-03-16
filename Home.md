# 1. Creating surface data
```
# Navigate to the CTSM site tools
cd /code/my_ctsm_code/tools/site_and_regional 
# Activate the Python environment
conda activate ctsm_pylib

# Create datasets for a single geographic point
./subset_data point --lat 50.9626 --lon 13.5651 \
--lon-type 180 \ # explicitly tell CTSM which longitude system you are using
--create-surface \
--uniform-snowpack \ # Simplify snow initialization
--outdir /glade/derecho/scratch/$USER/partiflux_inputs/ \ 
--site DE-Tha \ 
--dompft 8 \ # dominant plant functional type (PFT)
--create-user-mods \
--overwrite
```

Please find out the table for PFT indices [here](https://escomp.github.io/CTSM/release-clm5.0/tech_note/Ecosystem/CLM50_Tech_Note_Ecosystem.html).