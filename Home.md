```diff
@@ this page is obsolete and will be removed soon @@
```

# Testing PyVO

## Install forks

Create a virtual env

```bash
% conda  create -n lmpyvo python=3.8
% conda activate lmpyvo
% mkdir mivot-testing
% cd mivot-testing/
```

Install Astropy fork

```bash
% git clone https://github.com/lmichel/astropy.git
% cd astropy
% pip install -e .
```
Install Pyvo fork

```bash
% git clone https://github.com/lmichel/pyvo.git
% cd pyvo
% pip install -e .
```
## Download annotated data
Annotated data can be downloaded from an prototype TAP node serving XMM data.
The non-standard format is an experimental feature telling the server to annotate the query response on the fly.
```SQL
https://xcatdb.unistra.fr/xtapdb
format=application/mivot
query=SELECT TOP 10 IAUNAME,
       SC_EP_1_FLUX, SC_EP_1_FLUX_ERR,
       SC_EP_2_FLUX, SC_EP_2_FLUX_ERR,
       SC_EP_3_FLUX, SC_EP_3_FLUX_ERR,
       SC_EP_4_FLUX, SC_EP_4_FLUX_ERR,
       SC_EP_5_FLUX, SC_EP_5_FLUX_ERR,
       SC_EP_8_FLUX, SC_EP_8_FLUX_ERR,
FROM mergedentry
```
Data are mapped on the `Mango` draft model. `Mango` has a `Measure` extension for photometric data. This is a `GenericMeasure` with a pointer on a `PhoCal` (PhotDM) instance.

All this material has been developed used and modified along with the `MIVOT` development. 
- The mapping contains many tweaks
- The models have not been upgraded since 2021.

For this reason, the delivered VOTable has to be patched by hand in order to be readable by the client.
To work this around, the PyVO examples contains
- `xtapdb.flux.raw.xml` raw VOTable without annotations 
- `xtapdb.flux.xml` A Xtapdb output with corrected annotations 
- `xtapdb.flux.mivot.photdm.xml` annotation block with just phot calib. in GLOBALS
- `xtapdb.flux.mango.photdm.xml` annotation block mapping data rows on MANGO


# VOTable annotation with Astropy

Build an MIVOT annotation block from a file. 
We are not speaking here about the way to generated the annotations.
```python
from astropy.io.votable.tree import Resource, ModelMapping

with open(annotation_block) as mivot_file:
    mivot_block = mivot_file.read()
    model_mapping = ModelMapping(mivot_block)
```

Build a resource containing the annotation block
```python
meta_resource = Resource()
meta_resource.type = "meta"
meta_resource.model_mapping = model_mapping
```

Insert that resource into the first VOTable resource
```python
raw_votable = parse("....xml")
for resource in raw_votable.resources:
    resource.resources.append(meta_resource)
# save it or do whatever else
```


# Run the client prototype
```python
data_path = os.path.dirname(os.path.realpath(__file__))
votable = parse(os.path.join(cls.data_path, "pyvo/mivot/example/data/xtapdb.flux.xml"))
```
Build the model viewer
```python
mviewer = ModelViewer(None, parsed_votable=votable)
```

Get the GLOBALS filters data through the model viewer
```python
for xml_filter in mviewer._annotation_seeker.get_instance_by_dmtype("photdm:PhotometryFilter")["GLOBALS"]:
    photometryFilter = PhotometryFilter(xml_filter)
    print(f" {photometryFilter.name} {photometryFilter.bandwidth.start} "
          f"to {photometryFilter.bandwidth.stop} {photometryFilter.bandwidth.unitexpression} ")       

```

Read photometric data through the model viewer
```python
while self.mviewer.get_next_row()  is not None:     
    for mango_type in self.mviewer.get_model_component_by_type("mango:MangoObject"):
        mango_object = MangoObject(mango_type)                
        print(f"== Source {mango_object.identifier}")
        print("    Photometric data")
        for mango_parameter in mango_object._parameters:
            if mango_parameter.isPhotometry():
                filter = mango_parameter.measure.coord.coordSys.frame.photCal.photometryFilter
                print(f"    {mango_parameter.measure.coord.cval} +/- {mango_parameter.measure.error.radius}"
                      f"\tfilter {filter.name} {filter.bandwidth.start} "
                      f"to {filter.bandwidth.stop} {filter.bandwidth.unitexpression} ")       
        print("=============================")
```