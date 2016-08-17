# 4D BINNING 

The function ksp2frames() has many different options for binning of a signal for 4D reconstructions. This can be used stand-alone or in combination with FullRecon_SoS().

 In this case, the relevant parameters should be put in the struct P.binparams. Note that when using this function in combination with FullRecon_SoS; many of these parameters will be already set. However, many can optionally be changed to suit your needs.

* params.gatingchans: 		channels to use in self-gating
* params.gatingmethod=		'ZIP' / 'PCA'other sorting methods
* params.goldenangle : 		angle (in degrees) used for acquisition
* params.smoothingmethod:	'smooth';'none';'filter'
* params.filtertype=		'band-pass'/'low-pass'/'band-stop'
* params.smoothspan=5;		 value for MA-filter
* params.visualize: 		1=on; 0=off
* params.minpeakdistance=4 	minimum distance between peaks in the gating_signal
* params.sortingmethod='v'  	method of sorting the gating_singal: p=phase; v=value, p2=phase (2)
* params.nBins=6;		number of bins in which to sort the k-space
* params.Fs: 			sampling frequency (Hz)
* params.plotZIP: 1 		for test to see best ZIP channel
* params.PCAfreqband=[0.5 1] 	frequency band in which you expect your gating signal (for PCA) (in Hz)

* Example parameters for a 4D reconstruction:
* P.recontype='4D';
* P.binparams.sortingmethod='p2'
* P.sensitivitymaps=true
* P.sensitvitymapscalc='espirit'
* P.binparams.gatingmethod='PCA'
* P.binparams.PCAfreqband=[0.2 0.5]
* P.binparams.smoothingmethod='smooth'
* P.binparams.smoothspan=25;
* P.binparams.nBins=16;
* P.dynamicespirit=false;