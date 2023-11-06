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

epoch_value = Time(row_view.epoch.value, format="decimalyear")

c = SkyCoord(l=row_view.longitude.value * u.degree, 
             b=row_view.latitude.value * u.degree,
             distance=row_view.parallax.value * u.pc,
             pm_l_cosb=row_view.pmLongitude.value * u.mas / u.yr,
             pm_b=row_view.pmLatitude.value * u.mas / u.yr,
             frame='galactic',
             obstime=epoch_value)
```


### Plot of the source motion over time

We can now build the plot using values we get from the `apply_space_motion()` function:

```python
years = np.arange(2015, 2200, 10)
positions = [c.apply_space_motion(dt=year * u.year) for year in years]
lon = [pos.l.deg for pos in positions]
lat = [pos.b.deg for pos in positions]

plt.figure(figsize=(13, 9))
plt.plot(years, lon, label='Longitude (deg)')
plt.plot(years, lat, label='Latitude (deg)')
plt.title('Movement of the star over time')
plt.xlabel('Years')
plt.ylabel('Coordinates')
plt.legend()
plt.grid(True)
plt.show()
```

![plot](https://github.com/lmichel/pyvo/assets/57394764/5652c37f-767e-4fe4-beaa-7bf948642e77)

We can check here that the longitude (ra) and the latitude (dec) have different growth rates.

### Plot of object motion : dec=f(ra)

We can do another plot showing the Declination as a Function of Right Ascension.

```python
years = np.arange(2015, 2030, 1)
positions = [c.apply_space_motion(dt=(year - 2015) * u.year) for year in years]
ra = [pos.icrs.ra.deg for pos in positions]
dec = [pos.icrs.dec.deg for pos in positions]

plt.figure(figsize=(15, 9))
plt.plot(ra, dec)
plt.title('Epoch Propagation with MIVOT/Mango')
plt.xlabel('Right Ascension (RA) in degrees')
plt.ylabel('Declination (DEC) in degrees')
plt.grid(True)

for i, year in enumerate(years):
    plt.annotate(str(year), (ra[i], dec[i]), textcoords="offset points", xytext=(5, 5), ha='center')
plt.show()
```

![plot2](https://github.com/lmichel/pyvo/assets/57394764/b4924efd-3e6d-4e70-a079-ce6fb394f0e4)

This plot shows the evolution of stellar motion over the years as a linear function.

