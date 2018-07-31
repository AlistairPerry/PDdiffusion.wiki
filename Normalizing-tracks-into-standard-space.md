* Need to open up an interactive shell on HPC, with ANTs and MRtrix in the search path (check your bash profile)
* Would probably create a new directory to run these commands and store all the output

# Initial setup 
### For all iterations and potential subjects tracks

`warpinit 2009c_brain.nii 2009c_brain-[].nii -nthreads 1 -force`


# Subject-specific codes
## Grab required files

`rsync /path/to/subjseedconnectivitydir/brainFSbet.nii .`

`rsync /path/to/subjseedconnectivitydir/egtrack.tck .`

`rsync /path/to/subjseedconnectivitydir/brainFSintemp0GenericAffine.mat .`

`rsync /path/to/subjseedconnectivitydir/brainFSintemp1InverseWarp.nii.gz .`

`rsync /path/to/subjpreprocdir/diff2FSMR.mat .`



## Setup warp files for each subject

### Diffusion to anatomical

`warpinit brainFSbet.nii brainFS-[].nii -nthreads 1 -force`

`mrtransform brainFS-[].nii -linear diff2FSMR.mat tck2brainFS.mif -nthreads 1 -force`


### Anatomical to standard

`for i in 0 1 2; do WarpImageMultiTransform 3 2009c_brain-${i}.nii tck2MNI-${i}.nii -R 2009c_brain.nii -i brainFSintemp0GenericAffine.mat brainFSintemp1InverseWarp.nii.gz; done`

`warpcorrect tck2MNI-[].nii tck2MNI-corr.mif -nthreads 1 -force`



## Subject-specific track warping

### Warping diffusion tracks to anatomical T1 space

`tcktransform egtrack.tck tck2brainFS.mif egtrack2brainFS.tck -nthreads 1 -force`


### Warping tracks from anatomical T1 (from diffusion) to 2009c NLIN asym space 

`tcktransform egtrack2brainFS.tck tck2MNI-corr.mif egtrack2brainFS_MNI.tck -nthreads 1 -force`