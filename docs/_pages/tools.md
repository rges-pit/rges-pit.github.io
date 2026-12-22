---
permalink: /tools/
title: "Tools"
sidebar:
  nav: "docs"
description: "Open-source microlensing tools for Roman: modeling, simulation, and utilities with maintenance status and literature references."
---

Many software tools have been developed by members of the RGES-PIT. 
These include microlensing light-curve modeling codes, Roman image-level 
simulation tools, data-level simulation tools, galactic population synthesis 
modeling codes, and more. All tools are publicly hosted on GitHub.

&nbsp;  
Click on a tool below to access its repository which includes a README
file with additional details.

---

## Microlensing Modeling Software

* [`BAGLE`](https://github.com/MovingUniverseLab/BAGLE_Microlensing/tree/dev){:target="_blank"} — photometric and astrometric microlensing; Maintained: Yes (Moving Universe Lab); [Lu et al. (2026)](https://ui.adsabs.harvard.edu/abs/2025arXiv251203364L/abstract){:target="_blank"} 
* [`eesunhong`](https://github.com/rges-pit/eesunhong){:target="_blank"} - microlensing modeling code using image-centered ray shooting; Maintained: Yes (Olmschenk); [Bennett & Rhie (1996)](https://ui.adsabs.harvard.edu/abs/1996ApJ...472..660B/abstract){:target="_blank"}, [Bennett (2010)](https://ui.adsabs.harvard.edu/abs/2010ApJ...716.1408B/abstract){:target="_blank"}
* [`EXOZIPPy`](https://github.com/jdeast/exozippy/){:target="_blank"} - A global modeling code for microlensing, The python successor to EXOFASTv2; Maintained: Yes (Eastman)
* [`lcbinint`](https://github.com/NunotaKansuke/lcbinint){:target="_blank"} — python package with a C++ core for binary-lens microlensing magnification and light-curve calculations; Maintained: Yes (Nunota)
* [`MicroJAX`](https://github.com/ShotaMiyazaki94/microjax){:target="_blank"} — fully‑differentiable, GPU‑accelerated software for modeling microlensing light curves produced by binary, and triple lens systems, uses the image-centered ray shooting (ICRS) method of Bennett+2010; Maintained: Yes (Miyazaki); [Miyazaki & Kawahara (2025)](https://ui.adsabs.harvard.edu/abs/2025ApJ...994..144M/abstract){:target="_blank"}
* [`muLAn`](https://github.com/muLAn-project/muLAn){:target="_blank"} — Roman microlensing light‑curve fitting; Maintained: No (Cassan/Ranc); [Ranc & Cassan (2018)](https://ui.adsabs.harvard.edu/abs/2018ascl.soft11012R/abstract){:target="_blank"}
* [`MulensModel`](https://github.com/rges-pit/MulensModel){:target="_blank"} — user‑friendly single/binary lens fitting; Maintained: Yes (Poleski); [Poleski & Yee (2019)](https://ui.adsabs.harvard.edu/abs/2019A%26C....26...35P/abstract){:target="_blank"}  
* [`pyLIMA`](https://github.com/ebachelet/pyLIMA){:target="_blank"} — modeling and simulation toolkit; Maintained: Yes (Bachelet); [Bachelet et al. (2017)](https://ui.adsabs.harvard.edu/abs/2017AJ....154..203B/abstract){:target="_blank"}  
* [`RTModel`](https://github.com/valboz/RTModel){:target="_blank"} — hands‑off model fitting with built‑in interpretation; Maintained: Yes (Bozza); [Bozza (2024)](https://ui.adsabs.harvard.edu/abs/2024A%26A...688A..83B/abstract){:target="_blank"}
* [`sfit_minimizer`](https://github.com/jenniferyee/sfit_minimizer){:target="_blank"} — fitting utilities; Maintained: Yes; [Yee & Gould (2025)](https://ui.adsabs.harvard.edu/abs/2025PASP..137e4501Y/abstract){:target="_blank"}  
* [`SingleLensFitter`](https://github.com/MichaelDAlbrow/SingleLensFitter){:target="_blank"} — single‑lens fits with finite‑source effects; Maintained: No (Albrow)
* [`triplelens`](https://github.com/rkkuang/triplelens){:target="_blank"} — light curves and image positions for triple systems; Maintained: No (Kuang); [Kuang et al. (2021)](https://ui.adsabs.harvard.edu/abs/2021MNRAS.503.6143K/abstract){:target="_blank"}
* [`VBBinaryLensing`](https://github.com/valboz/VBBinaryLensing.git){:target="_blank"} — contour integration approach to binary lenses; Maintained: No; [Bozza (2010)](https://ui.adsabs.harvard.edu/abs/2010MNRAS.408.2188B/abstract){:target="_blank"}  
* [`VBMicrolensing`](https://github.com/valboz/VBMicrolensing/tree/main){:target="_blank"} — contour integration; single/binary/multiple lenses; Maintained: Yes (Bozza); [Bozza et al. (2025)](https://ui.adsabs.harvard.edu/abs/2025ascl.soft06005B/abstract){:target="_blank"}      

## Simulation Software

* [`Butterpy`](https://github.com/zclaytor/butterpy){:target="_blank"} — simulate starspot evolution and corresponding lightcurves; Maintained: Yes (Claytor); [Claytor (2022)](https://ui.adsabs.harvard.edu/abs/2022ApJ...927..219C/abstract){:target="_blank"}
* [`Dazzle`](https://github.com/MichaelDAlbrow/Dazzle){:target="_blank"} — over‑sampled image construction, difference‑imaging, transient detection, and difference‑image PSF photometry; Maintained: Yes (Albrow); [Albrow (2025)](https://ui.adsabs.harvard.edu/abs/2025AJ....169..297A/abstract){:target="_blank"}  
* [`GULLS`](https://github.com/gulls-microlensing/gulls/tree/dev){:target="_blank"} — microlensing survey simulator; Maintained: Yes (Penny); [Penny et al. (2013)](https://ui.adsabs.harvard.edu/abs/2013AAS...22143503P/abstract){:target="_blank"}  
* [`gapmoe`](https://github.com/NunotaKansuke/gapmoe){:target="_blank"} — code to construct Galactic microlensing priors from event-local histogram products generated by `genulens`; Maintained: Yes (Nunota) 
* [`genulens`](https://github.com/nkoshimoto/genulens){:target="_blank"} — simulate microlensing events using the Koshimoto Galactic model; Maintained: Yes (Koshimoto); [Koshimoto, Baba, & Bennett (2021)](https://ui.adsabs.harvard.edu/abs/2021ApJ...917...78K/abstract){:target="_blank"}   
* [`PopSyCLE`](https://github.com/jluastro/PopSyCLE){:target="_blank"} — code to simulate a model of the Milky Way including compact objects and multiple systems and perform a mock microlensing survey; Maintained: Yes (Lu); [Lam et al. (2020)](https://ui.adsabs.harvard.edu/abs/2020ApJ...889...31L/abstract){:target="_blank"}   
* [`SynthPop`](https://github.com/synthpop-galaxy/synthpop){:target="_blank"} — generate synthetic star catalogs following specified models and configurations; Maintained: Yes (Huston); [Klüter & Huston (2025)](https://ui.adsabs.harvard.edu/abs/2025AJ....169..317K/abstract){:target="_blank"}

## Miscellaneous

* [`GBTDS Optimizer`](https://github.com/mtpenny/gbtds_optimizer){:target="_blank"} — survey optimization utilities; Maintained: Yes (Penny)  
* [`jacscanomaly`](https://github.com/NunotaKansuke/jacscanomaly){:target="_blank"} — python package for scan-based anomaly detection in time-series light curves; Maintained: Yes (Nunota)
* [`nbi`](https://github.com/kmzzhang/nbi.git){:target="_blank"} — posterior estimation using neural bayesian inference; Maintained: Yes (Zhang); [Zhang, Bloom, & Hernitschek (2023)](https://ui.adsabs.harvard.edu/abs/2023mla..confE..38Z/abstract){:target="_blank"}
* [`popclass`](https://github.com/LLNL/popclass){:target="_blank"} — probabilistic lens classification; Maintained: Yes (LLNL); [Sallaberry et al. (2025)](https://ui.adsabs.harvard.edu/abs/2025JOSS...10.7769S/abstract){:target="_blank"}
* * [`pyAethra`](https://github.com/rges-pit/pyAethra){:target="_blank"} — A python package for the detection and alerting of microlensing and ffp candidates in Roman light curve data; Maintained: Yes (Vandorou)  
* [`pyLIMASS`](https://github.com/ebachelet/pyLIMA/tree/master/pyLIMA/pyLIMASS){:target="_blank"} — physical property estimates for lens systems; Maintained: Yes (Bachelet); [Bachelet, Hundertmark, Calchi Novati (2024)](https://ui.adsabs.harvard.edu/abs/2024AJ....168...24B/abstract){:target="_blank"}
* [`THOR/HAMRR`](https://github.com/skterry/THOR){:target="_blank"} — data reduction pipeline and catalog service for precursor datasets in Roman GBTDS fields; Maintained: Yes (Terry); [Terry & Anderson (2026)](https://ui.adsabs.harvard.edu/abs/2026RNAAS..10..167T/abstract){:target="_blank"}

We would like this to be a comprehensive list. If you have an open-source code you would like to contribute, please tell us about it using the [submit form]({{ site.url }}{{site.baseurl }}/submit/).
