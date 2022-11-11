# Testing PyVO

## Install forks

Create a virtual env

```bash
% conda  create --name astropy-testing python=3.8
% conda activate astropy-testing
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
```
http://dc.zah.uni-heidelberg.de/tap/sync

SELECT TOP 10 twomass."data".mainid , twomass."data".hmag, twomass."data".jmag, twomass."data".kmag
 FROM  twomass."data"
```