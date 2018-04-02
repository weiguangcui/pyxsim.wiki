Welcome to the pyxsim wiki!

```python

import yt
import os, sys
import numpy as np
from yt.utilities.cosmology import Cosmology
from yt.frontends.gadget.definitions import gadget_field_specs
import pyxsim

Myxdef = ("Coordinates",
          "Velocities",
          "ParticleIDs",
          "Mass",
          ("InternalEnergy", "Gas"),
          ("Density", "Gas"),
          # Need to include this (NE block in simulation snapshot) for
          # corrected temperature field.  !!!Need to change mu for this simulation!!!
          ("ElectronAbundance", "Gas"),
          ("NeutralHydrogenAbundance", "Gas"),
          ("SmoothingLength", "Gas"),
          ("StarFomationRate", "Gas"),
          ("Age", ("Stars", "Bndry")),
          ("Z", ("Gas", "Stars")),
          ("Temperature", "Gas"),
          )

gadget_field_specs["my_def"] = Myxdef
ds = yt.load("Your simulation snapshots file name", field_spec="my_def")
if ds.current_redshift < 1.0e-9:
    redshift = 0.000
else:
    redshift = ds.current_redshift

cc, rr = np.array([500000,500000,500000]), 3000  # cluster centre and radius
sp = ds.box(cc-rr, cc+rr)  # select the cluster

# resectied to XMM Newton telescope
emin = 0.01     # The minimum energy of the spectrum in keV
emax = 20.0    # The maximum energy of the spectrum in keV
nchan = 10000   # The number of spectral channels
apec_vers = "3.0.7"  # The version identifier string for the APEC files. Default: "2.0.2"
apec_root = "/home2/weiguang/.local/spectral/modelData/"
# The directory where the APEC model files are stored.
# Optional, the native pyxsim files will be used if a location is not
# provided.
apec_model = pyxsim.TableApecModel(emin, emax, nchan, apec_root=apec_root,
                                   apec_vers=apec_vers, thermal_broad=False)

T_apec = pyxsim.ThermalSourceModel(apec_model, Zmet=("Gas", "Z"), kT_min=emin,
                                   kT_max=emax, n_kT=nchan, method='invert_cdf')

photons = pyxsim.PhotonList.from_data_source(sp, redshift, eff_A, exp_tn, T_apec)

N_H = 0.1  # galactic column density in units of 10^{22} cm^{-2}
# forground galactic absorption model TB
abs_TBabs = pyxsim.TBabsModel(N_H)

events = photons.project_photons(normal='z', absorb_model=abs_TBabs)
athena_wfi = pyxsim.Athena_WFI(events)
athena_wfi.write_fits_image("Your out put file name.fits", clobber=True)

```