# 1. Creating surface data
```
# Navigate to the CTSM site tools
cd /code/my_ctsm_code/tools/site_and_regional 
# Activate the Python environment
conda activate ctsm_pylib

# Create datasets for a single geographic point
# Navigate to the CTSM site tools
cd /code/my_ctsm_code/tools/site_and_regional 
# Activate the Python environment
conda activate ctsm_pylib

# Site-specific information
export my_lat=50.9375
export my_lon=13.5625
export my_site=DE-Tha
export YRSTART=2000
export YREND=2014
```
Create datasets for a single geographic point

```
./subset_data point \
   --lat $my_lat \
   --lon $my_lon \
   --lon-type 180 \
   --site $my_site \
   --create-surface \
   --create-datm \
   --uniform-snowpack \
   --datm-syr $YRSTART \
   --datm-eyr $YREND \
   #--dompft=3 \
   --outdir /glade/work/lyujie/partiflux_input \
   --overwrite
```

Please find out the table for PFT indices [here](https://escomp.github.io/CTSM/release-clm5.0/tech_note/Ecosystem/CLM50_Tech_Note_Ecosystem.html).