Welcome to the R4D wiki!

#GoldenAngle Stack-of-Stars reconstruction README v1.0
This works in combination with Gyrotools and the BART toolbox! 

### Acquiring a dataset 
TO DO: describe patch settings

### Reconstruction
Be sure to add MRecon, BART toolbox and the Golden Angle paths to your matlab search path!
A reconstruction can be started with the command: GoldenAngle(); 
You will be asked to pick the .raw file to reconstruct, and a 3D measurement of the full dataset will be reconstructed and saved as a Nifti. A .txt file will be saved in the same locations, listing the parameters used for reconstruction.
You can specify options in a structure parameter P, and start the reconstruction with GoldenAngle(P);
An MRecon output MR, and a full parameter list P can be ouput: [MR,P]= FullRecon_SoS(P);


### List of optional parameters
* P.folder              		full path of folder where raw files are located (include / at the end)
* P.file                		filename of .raw scan file
* P.resultsfolder       		full path of folder where results should be saved (standard P.folder/Results)
* P.coil_survey         		filename of .raw coil_survey file
* P.sense_ref           		filename of .raw sense_ref file
* P.recontype           		'3D'; 'DCE'; '4D' (standard:3D)
* P.sensitivitymaps      		true/false; use of sense maps for coil combinations (standard false)
* P.sensitvitymapscalc  		way of calculating sensitivity maps: sense (standard)/espirit
* P.dynamicespirit		true/false (for 4D/DCE), estimates maps from frame data instead of all data 

* P.channelcompression 		true/false: standard false
* P.cc_nrofchans        		number of channels used for compression
* P.spokestoread        		vector specifying channel numbers to use (standard:all)
* P.channelstoread      		vector specifying spokes to read (standard:all)
* P.reconresolution     		vector of matrix size (x,y,z) (buggy)

* P.binparams            		%structure of parameters to use for binning when using 4D reconstruction (see README)

### More info on some parameters:
P.sensitivitymaps      
False: sum-of-squares will be used for coil combinations (standard)
True: sense maps will be used for coil combinations

P.sensitvitymapscalc  
'sense':  sense maps will be calculated from measured coil_survey and sense_ref scans. If these are not provided in P.coil_survey and P.sense_ref, you will be asked to specify the files. (standard)
'espirit': sense maps will be calculated from the center of k-space

If you do a dynamic reconstruction (4D/DCE) you can choose to make sensitivity maps based on the frame-data only. This option can be done with the option P.dynamicespirit=true
 
P.recontype
*'3D': all the spokes in the datasets will be used to reconstruct one dataset. (standard)
*'4D': A retrospectively gated 4D reconstruction with a CS TV constraint will be used
*'5D': A 4D recon for multiple echo times. Binning signal of first echo will be used for all echoes.
*'DCE': A specified number of spokes will be used per frame. Reconstruction used CS with a TV constraint.