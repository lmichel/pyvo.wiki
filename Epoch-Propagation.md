# Epoch Propagation using MIVOT

## Get the model view on the last read data row

```python
import os
from pyvo.utils import activate_features
from pyvo.mivot.viewer.model_viewer import ModelViewer

activate_features('MIVOT')
data_path = os.path.dirname(os.path.realpath(__file__))

# real file available at 
# https://github.com/lmichel/pyvo/blob/feature_mivot/pyvo/mivot/tests/data/simple-annotation-votable.xml
votable = os.path.join(data_path, "any-votable.xml")
m_viewer = ModelViewer(votable)
row_view = m_viewer.get_next_row_view()
```
The `row_view` gives the hierarchy of the data objects with their value.

In this way you can access to any value of any object in the model. e.g.:

```python
>>> print(row_view.Coordinate_coosys.PhysicalCoordSys_frame.spaceRefFrame.value)
>>> ICRS
```
## Plot graphs using MIVOT annotations

Now that we have all the data for the row in `row_view`, we can use it to do a plot using matplotlib.

We first build the SkyCoord object:

```python
import astropy.units as u
from astropy.time import Time
from astropy.coordinates import SkyCoord
import matplotlib.pyplot as plt
import numpy as np

c = SkyCoord(distance=(1.0 / row_view.parallax.value) * u.pc,
                 radial_velocity=row_view.radialVelocity.value * u.km / u.s,
                 ra=row_view.longitude.value * u.degree, dec=row_view.latitude.value * u.degree,
                 pm_ra_cosdec=row_view.pmLongitude.value * u.mas / u.yr,
                 pm_dec=row_view.pmLatitude.value * u.mas / u.yr,
                 frame=row_view.Coordinate_coosys.PhysicalCoordSys_frame.spaceRefFrame.value.lower(),
                 obstime=Time(row_view.epoch.value, format="decimalyear"))
```


### Plot of the source motion over time

We can now build the plot using values we get from the `apply_space_motion()` function:

```python
years = np.arange(2015, 2200, 10)
positions = [c.apply_space_motion(dt=year * u.year) for year in years]
ra = [pos.icrs.ra.deg for pos in positions]
dec = [pos.icrs.dec.deg for pos in positions]

plt.figure(figsize=(10, 6))
plt.plot(years, ra, label="RA (Right Ascension)")
plt.plot(years, dec, label="DEC (Declination)")
plt.xlabel("Years")
plt.ylabel("Coordinates (degrees)")
plt.title("Star's Movement Over Time")
plt.legend()
plt.grid(True)
plt.show()
```
![plot_final1](https://github.com/lmichel/pyvo/assets/57394764/e3f42729-a5c1-4b79-a9a5-33bb159e79ea)

We can check here that the longitude (ra) and the latitude (dec) have different growth rates.

### Plot of object motion : dec=f(ra)

We can do another plot showing the Declination as a Function of Right Ascension.

```python
years = np.arange(2015, 2030, 1)
positions = [c.apply_space_motion(dt=year * u.year) for year in years]
ra = [pos.icrs.ra.deg for pos in positions]
dec = [pos.icrs.dec.deg for pos in positions]

plt.figure(figsize=(14, 9))
plt.plot(ra, dec)
plt.xlabel("Right Ascension (RA) in degrees")
plt.ylabel("Declination (DEC) in degrees")
plt.title("Epoch Propagation with MIVOT/Mango")
plt.grid(True)
for i, year in enumerate(years):
    plt.annotate(str(year), (ra[i], dec[i]), textcoords="offset points", xytext=(5, 5), ha='center')
plt.show()
```
![plot_final2](https://github.com/lmichel/pyvo/assets/57394764/0447d6f8-9a6c-4a7f-bf59-f45ff9a993f8)

This plot shows the evolution of stellar motion over the years as a linear function.

