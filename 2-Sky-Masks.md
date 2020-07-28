This is how you can create a mask for the _Fermi_-LAT sky.

### What you can do:
  * mask the Galactic plane below B and above -B, B being the Galactic latitude.
  * mask the point sources of a given _Fermi_-LAT source catalog with a disc of fixed radius.
  * mask the extended sources of a given _Fermi_-LAT source catalog.
  * mask the Southern Hemisphere (below a given B)
  * mask the Northern Hemisphere (above a given B)
  * mask the point sources of a given _Fermi_-LAT source catalog with a radius defined according to the LAT point spread function (at the energy given in the configuration file) and each source brightness.
  * produce a set of masks for your analysis using the datafluxmap config file

## Single Mask
-------
### Setting the configuration file:
Let's start by taking a look the configuration file: config/config_mask.py:

    OUT_LABEL = 'Mask_gp25_src4fgl.fits'                                                                                                                     

    NSIDE = 128                                                                                                                                                      
    SRC_CATALOG = '/path/to/the/fermiLAT/catalog/gll_psc_v19_4FGL.fit'
    EXTSRC_CATALOG = '/path/to/the/fermiLAT/catalog/gll_psc_v19_4FGL.fit'
    SRC_MASK_RAD = 1 #[deg]                                                                                                                                               
    GP_MASK_LAT = 25. #[deg]

    # Only for weighted mask use in function "mask_src_fluxPSFweighted_1"
    PSF_FILE = os.path.join(X_CONFIG, 'fits/psf_SV_t32.fits')
    ENERGY = 1000 #[MeV]

    # Only for Northen/Southern hemisphere masks
    NORTH_LAT = 80 # mask above this latitude 
    SOUTH_LAT = -2 # mask below this latitude

### Example:

To run built a mask map (NSIDE=128) covering the Galactic plane at |b|<25 deg and the point sources of the 4FGL catalog:

    >>> python bin/mkmask.py -c config/config_mask.py --srcmask True --gpmask flat 

This will create the file with the mask map in HEALPix format:

    output/fits/Mask_gp25_src4fgl.fits

To see the option availabe for bin/mkdataselection.py type:

    >>> python bin/mkmask.py -h

## Smart Mask
-----