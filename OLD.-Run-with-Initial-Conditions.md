# 1) Generate ICS
Here we generate initial conditions for the model from AMM15, using daily outputs. We use the Matlab script [MakeICS_UK500.m](https://github.com/NOC-MSM/UK500/blob/master/BUILD_CFG/INITIAL_CONDITION/MakeICS_UK500.m).   
The script uses some UK500 data, its ```domain_cfg.nc``` file, as well as either the ```nemo_mask.nc``` or the ```mesh_mask.nc```. The latter can be generated from a tide only run (see [section 02](https://github.com/NOC-MSM/UK500/wiki/02.-Run-with-tidal-boundaries-only)) and setting ```ln_meshmask = .true.``` in the namelist, and the re-building the ```mesh_mask_*.nc``` into one file.

Assuming you have these files, on Livljobs, open ```MakeICS_UK500.m``` .    
Set the paths to point to the UK500's and AMM15's files, and the path for you output ICS: 

```
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%                       USER PARAMETERS
%% FILES
%child model
dom500 = '<Path_to_UK500_Domain_file>/domain.0m_cfg.nc';
mask500='<Pat[?4mUK500_MeshMask_File>/mesh_mask.nc';
% nemo mask
bdy_msk = ncread('<Path_To_NemoMask>/nemo_mask.nc','bdy_msk');
bdy_msk=double(bdy_msk);

%parent model
dom15='<Path_to_AMM15_Domain_File>/GEG_SF12.nc'; %file used by ryan for chamfer
mask15='<Path_to_AMM15_MeshMask>/mesh_mask.nc'; % file gen by R. for chamfer

file15T='<Path_to_AMM15input>/CHAMFER_1d_19940501_19940531_25hourm_grid_T.nc'; %'/projectsa/CHAMFER/MakeRestart/AMM15input/CHAMFER_1d_19930701_19930731_25hourm_grid_T.nc';
file15U='<Path_to_AMM15input>/CHAMFER_1d_19940501_19940531_25hourm_grid_U.nc'; %'/projectsa/CHAMFER/MakeRestart/AMM15input/CHAMFER_1d_19930701_19930731_25hourm_grid_U.nc';
file15V='<Path_to_AMM15input>/CHAMFER_1d_19940501_19940531_25hourm_grid_V.nc'; %'/projectsa/CHAMFER/MakeRestart/AMM15input/CHAMFER_1d_19930701_19930731_25hourm_grid_V.nc';

%% SELECT PERIOD to use for generating ICS 
day = 1; %pick first day of file

%% OUTPUT FILE NAME 
filename = '<Path_For_the_Output_File>/UK500_ICS_y1994m05d01.nc'; %name of the ICS file that will be generated
```

Depending on whether you want to use the ```nemo_mask.nc``` or the ```mesh_mask.nc``` to mask out the final output, select one method in ```MakeICS_UK500.m```, but commenting/uncommenting one of the two sections below. 

```
% method 1 with mesh_mask 
% salinity_3d=salinity_3d.*mask_t500;
% temperature_3d=temperature_3d.*mask_t500;

% method 2 with nemo_mask.nc
salnew = salinity_3d;
tempnew = temperature_3d;
for lev = 1:31
salnew(:,:,lev) = salinity_3d(:,:,lev).*bdy_msk;
tempnew(:,:,lev) = temperature_3d(:,:,lev).*bdy_msk;
end
salinity_3d=salnew;
temperature_3d = tempnew;
``` 

now open Matlab and run the ```MakeICS_UK500.m``` script. It will take about 4h30 to run and generate the ICS.

NOTE: to apply some change to the ICS during tests and modify the salinity (over all 3d levels) after generating the ICS we used the script [HackICS.m](https://github.com/NOC-MSM/UK500/blob/master/BUILD_CFG/INITIAL_CONDITION/HackICS.m)
# 2) Run with ICS

Now move your files to archer into your ```$WDIR/UK500/INPUTS/ICS/``` directory and then use the [run_Tide_ERA5_ICS_BDY_WAD.sh](https://github.com/NOC-MSM/UK500/blob/master/SCRIPTS/run_Tide_ERA5_ICS_BDY_WAD.sh) to setup your directory and run. 