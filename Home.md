Welcome to the ChiaSigScaled wiki!

# ChiaSigScaled
ChIA-PET Interaction Caller

## Overview
Jonas Paulsen published "[A statistical model of ChIA-PET data for accurate detection of chromatin 3D interactions](https://www.ncbi.nlm.nih.gov/pubmed/?term=25114054)" 
which provides a model parameterized by empirical data that improve the specificity of called significant ChIA-PET interactions.

Unfortunately, we grew tired of waiting for the program to complete a ChIA-PET library output from a NextSeq. ChiaSigScaled is a heavily optimized implementation adapted from the [original code by Paulsen](http://folk.uio.no/jonaspau/chiasig/). A total of 44 optimization iterations have been completed to address various critical code hotspots. Optimization decisions have been made while maintaining the same results from Paulsen published paper dataset.


## Download

[ChiaSigScaled release](https://github.com/cheehongsg/ChiaSigScaled/releases)

## Installation

We have run ChiaSig(Scaled) successfully on Linux (Debian, SUSE, CentOS, Ubuntu) and Mac (El Capitan v10.11.6) system.

C++ compiler such as GNU C++ Compiler (g++).

To install ChiaSig(Scaled):
```
tar -zxvf ChiaSigScaled-v1.19.44.tar.gz
cd ChiaSigScaled-1.19.44

# remove executable to trigger compilation via make
rm ChiaSig

# build the executable
make

# takes less than a minute
```

## Quick start


### Demo data

You could try out the original demonstration data set from Paulsen's publication. Both K562Pol2.bedpe and Mcf7Pol2.bedpe are available in the demo subfolder.

### Interaction statistical significance assessment

You may simply run the program with the default parameters per the original ChiaSig program.

```
# run per original ChiaSig program
./ChiaSig K562Pol2.bedpe >K562Pol2.css.t1.sig.bedpe 2>K562Pol2.css.t1.sig.bedpe.log

# run per original ChiaSig program
./ChiaSig Mcf7Pol2.bedpe >Mcf7Pol2.css.t1.sig.bedpe 2>Mcf7Pol2.css.t1.sig.bedpe.log
```

Alternatively, you may speed up the run using multithreading if you have multiple cores or CPUs.

```
# speed up with multiple cores; assume you have 16 cores
./ChiaSig -t 16 K562Pol2.bedpe >K562Pol2.css.t16.sig.bedpe 2>K562Pol2.css.t16.sig.bedpe.log

# speed up with multiple cores; assume you have 16 cores
./ChiaSig -t 16 Mcf7Pol2.bedpe >Mcf7Pol2.css.t16.sig.bedpe 2>Mcf7Pol2.css.t16.sig.bedpe.log
```

### Results

See results *.sig.bedpe in demo subfolder.

Run | K562Pol2.bedpe | Mcf7Pol2.bedpe
--- | --- | ---
ChiaSig<br>(v093, Paulsen)| 44m 2s<br>K562Pol2.ChiaSigv093.sig.bedpe<br>(3,451 interactions) | 50m 28s<br>Mcf7Pol2.ChiaSigv093.sig.bedpe<br>(6,092 interactions)
ChiaSig<br>-t 1 | 3m 59s<br>K562Pol2.css.t1.sig.bedpe<br>(3,644 interactions) | 3m 55s<br>Mcf7Pol2.css.t1.sig.bedpe<br>(6,313 interactions)
ChiaSig<br>-t 4 | 1m 0s<br>K562Pol2.css.t4.sig.bedpe<br>(3,621 interactions) | 1m 14s<br>Mcf7Pol2.css.t4.sig.bedpe<br>(6,311 interactions)
ChiaSig<br>-t 16 | 23s<br>K562Pol2.css.t16.sig.bedpe<br>(3,621 interactions) | 25s<br>Mcf7Pol2.css.t16.sig.bedpe<br>(6,311 interactions)

ChiaSigScaled performs floating point computation with data type double rather than float. Consequently, we see that it returns a small amount of additional interactions compared to the original ChiaSig. ChiaSigScaled result set is a superset of ChiaSig result.

### ChiaSig parameters

Please read the documentation from the original ChiaSig distribution.

The most critical parameters in ChiaSig(Scaled) is -t or --thread which controls the number of threads utilized for computation.

For completeness, these are the additional parameters introduced in ChiaSig(Scaled).

Parameters | Description
--- | ---
-t &lt;int&gt;<br>--thread &lt;int&gt; | Number of threads (default is 1)
-N &lt;int&gt;<br>--Quantiles &lt;int&gt; | (accepted multiple times)<br>Specify (multiple) number of quantiles to use for estimating the expected number of interactions given the genomic distance. (See -n option.) This output a tabulated list of results for comparison to select the best quantiles.
-z<br>--resource | Only report essential resource metrices.<br>(To assist in resource estimation to complete the run.)
-P<br>--printall | Print all interactions regardless of significance<br>(For debugging)