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
```SQL
SELECT IAUNAME,
       SC_EP_1_FLUX, SC_EP_1_FLUX_ERR,
       SC_EP_2_FLUX, SC_EP_2_FLUX_ERR,
       SC_EP_3_FLUX, SC_EP_3_FLUX_ERR,
       SC_EP_4_FLUX, SC_EP_4_FLUX_ERR,
       SC_EP_5_FLUX, SC_EP_5_FLUX_ERR,
       SC_EP_8_FLUX, SC_EP_8_FLUX_ERR,
FROM mergedentry
```
There is for now no service able to deliver valid annotated VOTable
```
data_path = os.path.dirname(os.path.realpath(__file__))
votable = parse(os.path.join(cls.data_path, "pyvo/mivot/example/data/xtapdb.flux.xml"))
```