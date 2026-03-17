Please use `ctsm5.4.021` and `--compset 2000_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP`.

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
   --create-datm \ # double-check
   #--uniform-snowpack \
   --datm-syr $YRSTART \
   --datm-eyr $YREND \
   #--dompft=3 \
   --outdir /glade/work/lyujie/partiflux_input \
   --overwrite
```

We do not specify PFT here. A full list for PFT indices can be found [here](https://escomp.github.io/CTSM/release-clm5.0/tech_note/Ecosystem/CLM50_Tech_Note_Ecosystem.html).

# 2. AD 

```
cd ~/code/my_ctsm_code/cime/scripts
./create_newcase --case /glade/work/lyujie/partiflux_case --res CLM_USRDAT --compset 2000_DATM%1PT_CLM60%BGC_SICE_SOCN_SROF_SGLC_SWAV_SESP --output-root /glade/derecho/scratch/lyujie/partiflux_output --run-unsupported --user-mods-dir 
```

Then go to your case directory. We are cycling the forcings of available years from FLUXNET for 200 years in AD spin up mode and then 100 years in regular spin up mode.
```
cd /glade/work/lyujie/partiflux_case
#./xmlchange --force CLM_USRDAT_DIR=/glade/work/lyujie/forcing_DE-Tha/DE-Tha
./xmlchange --force PTS_LON=$my_lon
./xmlchange --force PTS_LAT=$my_lat
#./xmlchange --force DATM_PRESAERO=SSP3-7.0
#./xmlchange --force DATM_CO2_TSERIES=SSP3-7.0
#./xmlchange --force DATM_PRESNDEP=SSP3-7.0
#./xmlchange --force MPILIB=mpi-serial
#./xmlchange --force PIO_TYPENAME=netcdf
./xmlchange --force --force DATM_YR_ALIGN=$YRSTART,DATM_YR_END=$YREND,DATM_YR_START=$YRSTART
./xmlchange --force CLM_ACCELERATED_SPINUP=on
./xmlchange --force --force CLM_FORCE_COLDSTART=on
./xmlchange --force --force STOP_N=100
./xmlchange --force --force RESUBMIT=1
./xmlchange --force RUN_STARTDATE=1000-01-01
./xmlchange DATM_YR_START=2000,DATM_YR_END=2000,DATM_YR_ALIGN=2000
./xmlchange CLM_ACCELERATED_SPINUP=on,CLM_FORCE_COLDSTART=on
./xmlchange RUN_STARTDATE=1000-01-01

```
Then, modify `user_nl_datm`,
```
echo 'fsurdat = "/glade/work/lyujie/partiflux_input/surfdata_DE-Tha_hist_2000_16pfts_c260316.nc"' >> user_nl_clm
echo 'hist_nhtfrq(1)=-24' >> user_nl_clm
echo 'hist_mfilt(1)=365' >> user_nl_clm
```
Then, set up your case:
```
./case.setup
./case.build
./preview_namelists
#./case.submit
```
Also, modify user_nl_datm, but I do not know why?
```
echo "taxmode = 'cycle','cycle','cycle'" >> user_nl_datm
```
Somehow, it does not work, then I put some codes:

```
./xmlchange STOP_OPTION=nyears
./xmlchange STOP_N=200
./xmlchange REST_N=50
./xmlchange REST_OPTION=nyears
./xmlchange RESUBMIT=0
./xmlchange RUN_TYPE="startup"
./xmlchange JOB_WALLCLOCK_TIME=03:00:00
./xmlchange walltime=03:00:00
./xmlchange CONTINUE_RUN=FALSE
./xmlchange MAX_TASKS_PER_NODE=1
./xmlchange MAX_MPITASKS_PER_NODE=1
./xmlchange NTASKS=-1

./xmlchange DATM_CLMNCEP_YR_ALIGN=1
./xmlchange RUN_STARTDATE=0001-01-01

./xmlchange DATM_CLMNCEP_YR_START=1996
./xmlchange DATM_CLMNCEP_YR_END=2014

./xmlchange CLM_FORCE_COLDSTART=on
./xmlchange CLM_ACCELERATED_SPINUP=on
```
And forcing data 
```
./xmlchange DIN_LOC_ROOT_CLMFORC="/glade/work/lyujie/forcing_DE-Tha/DE-Tha"
```
Then, I re-do 
```
./case.setup
./preview_namelists 
./case.build
./case.submit
```

# Requirement for output
- Temporal scale: 30-min
- Format: nc
- Variables: 
- Naming: site_name_CLM.nc