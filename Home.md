# Introduction

[Warner](https://www.cambridge.org/core/books/numerical-weather-and-climate-prediction/48312A47D19038F6503BB4E69D3B03A6) (2011) established three main components of equal importance in atmospheric research, illustrated in **Fig. 1**. Warner claimed, 
> "We should avoid the tendency to start running the model before we have learned all that we can from theory and observations."

> "It is the author's experience that using the model early in the process only prolongs the amount of time required to complete a research project or a thesis."

<img width="257" height="226" alt="image" src="https://github.com/user-attachments/assets/610e2fd0-e9d6-4b3d-a590-aa2359e64df0" />

**Fig. 1.** Illustration of the equal importance of observations, theory, and models as tools in atmospheric research.

Atmospheric models are good tools for evaluating the impact of historical or future landscape changes on climate, such as urban expansion or a set of projected mining activities in the region. Despite urban areas covering only a small percentage of the land surface, their impacts on local and regional climate can be substantial. The urban heat island is a well-known consequence of disordered urbanization on local meteorological conditions, with thermal effects that can increase by 5-10°C over periods longer than two to three days.

Air quality models typically represent (i) multiple sources and species of pollutants, (ii) chemical reactions among species from anthropogenic and natural sources, (iii) transport and diffusion, and (iv) interactions of pollutants with cloud, precipitation, and radiation. The latter, in air quality models, is called the **online** approach (e.g., WRF-Chem).

Because atmospheric extremes tend to be associated with small-scale features -such as convective events, strong fronts, and terrain-induced downslope winds-, it is understandable that coarse-resolution global-model-based analyses or predictions will tend to underestimate extremes meteorological regimes. Therefore, the majority of atmospheric models use limited-area domains for downscaling from low to high horizontal/vertical spatial resolution. A hint for better results in lateral boundaries should be set up in the model configuration at a distance sufficiently far from the area of meteorological interest on the grid (> 10 grid cells). According to Warner (2011), we can avoid the negative effects of the boundaries to remove waves that can pollute our simulation due to numerical errors.

# Experiment design
If we start a "green project", which means without previous studies related to model configurations, we would run several simulations for a short period of time using different configurations. We would compare these short simulations with the observations. After that, we would re-run the same experiments with the best parametrizations and spatial model configurations.

Otherwise, we have to review previous model configurations performed in our study area, such as occurred in southeastern Brazil, as well as in the U.S., where researchers use the CONUS (continues U.S.) domain. If previous studies in Brazil established good experiment design in model configurations, we would continue with those suggestions unless your thesis would improve them. 

Parameterization ('little models inside the atmospheric model') involves the representation of a process in terms of its known relationship to dependent variables resolved on the grid model. This means that if the grid is coarse enough to resolve cloud formation, we need a parameterization to resolve it within the grid. Other parameterizations are always needed, such as those for radiation interactions, because this physical process occurs at a molecular scale resolution. So, spending time designing and thinking about your experiments before you actually run them will help you avoid these criticisms in the future. 

Overall, the suggestion for running the model is to practice x3. Always remember that when you choose your resolution, you will also need to test the model to ensure it can capture the features you want to study. The resolution you choose will depend on different factors, such as (i) the type of meteorological system you want to represent, (ii) the available computing resources, and (iii) weather or climate simulations for applied environmental studies (i.e., air quality, urban heat island, convective systems).

In dynamical downscaling modeling, we will need to provide it with two kinds of data, which usually come from global climate models or reanalysis:

* **Initial conditions (IC)**: The model knows the state of the system at the start of the simulation. What do you prefer? Start with zeros, or with a more-or-less average start of real conditions?
* **Lateral boundary (BC)**: The model needs information at its boundaries to be able to run. What happens with the dust coming from the Sahara Desert or the humid mass from the Amazon entering the lateral model domain? **Fig. 2** illustrates the lateral boundary conditions.


<img width="637" height="304" alt="image" src="https://github.com/user-attachments/assets/63699cfc-eeaa-4793-9ba7-1b7b79710dea" />

**Fig. 2.** Illustration of lateral boundary conditions where WRF will calculate from global model outputs.

There are negative impacts of lateral boundary conditions (LBCs) on the limited area modeling due to six parts (Warner, 2011):

* Low  resolution of LBC data
* Errors in the meteorology of the LBCs
* Lack of interactions with larger scales
* Noise generation
* Physical-process parameterization inconsistencies
* Phase- and group-speed contracts (seen in numerical model approximation) 

The interpolation process can introduce errors in child modeling domains, but the central area is typically less affected than the northern or southern regions. This can happen if we downscale our model from 100 km to 10 km. To avoid these errors, it is recommended to use a 3:1 (**Fig. 3**). Under your risk, you can also use the 5:1 ratio.

<img width="496" height="347" alt="image" src="https://github.com/user-attachments/assets/8fafb1f9-e39b-4a61-a4bf-a194f06cece7" />

**Fig. 3.** Illustration of nested domains using data from global model outputs or reanalysis. In this case, it is needed to add more modeling area to the east due to stronger winds coming from the east and southeast. 

Geographical projections can add errors to the model. To avoid these errors, choose the appropriate projections. In southeastern Brazil, we can usually use either the Mercator or the Lambert projection. Overall, consider the latitudes of your model domain to select an adequate projection:

* **Polar**: polar stereographic projection (60 to 90 degrees, south or north).
* **Tropical region**: Mercator projection (0 to 25 degrees, south or north).
* **Middle latitudes**: Lambert conformal projection (25 to 60 degrees, south or north).

**Vertical vs. horizontal resolution**: One aspect many people forget is that if you increase the horizontal resolution, you must likely need to increase your vertical resolution as well. So, you will need to test to ensure you have added enough vertical levels to your simulation. For southeastern Brazil, we obtained good simulation results when we set the grid spacing to 3 km and 41-45 vertical levels.

# WRF Preprocessing System (WPS)
The WPS is a set of three programs whose collective role is to prepare input for the real program in real-data simulations. Each program performs one stage of the preparation. The most important components of WRF are four:

* Design your experiment,
* Prepare geographical information that WRF needs,
* Convert meteorological data into a WRF format (netCDF),
* Prepare data to be used by WRF.

The `namelist.wps` is the 'recipe' for preparing the data required by the WRF model; without WPS, we cannot run WRF. **Fig. 4** shows the flowchart for running WPS and the WRF model, with a link to the WRF User's guide. It is also important for you to check the WRF User's Guide from time to time.

<img width="685" height="278" alt="image" src="https://github.com/user-attachments/assets/159e9751-ed2b-47f1-8b1c-9d0d2435c30c" />

**Fig. 4.** Chartflow of WPS programs. Source: https://www2.mmm.ucar.edu/wrf/users/wrf_users_guide/build/html/wps.html.

We have sections within the `namelist.wps`:

* & share: dates and domains.
* & geogrid: defines the size of the domain, projection, and resolution. You can use a script from the terminal: `ncl utility/plotgrids_new.ncl`.
* & ungrib: referred to LBC.
* & metgrid: information about the meteorological information.

`e_we` and `e_sn` refer to the number of points to west-east and south-north directions, respectively.

## Static data to the domain model by running geogrid
**Geogrid** program processes geographical information based on the experiment design you have chosen. This program defines model domains and interpolates static geographical data to the grids.

If your ratio is 3:1, then your `e_we` and `e_sn` for your nest should be `3x + 1`. For example, if we want the nest to have 90 grid points by 90 grid points, then the `e_we` and `e_sn` values should be: 3*30 + 1 = 91.

```
./geogrid.exe
```

After running `geogrid.exe`, you will get one or more files (geo_em.d0x.nc), depending on the number of domains. You can see the created files by writing on the terminal `ncdump -h geo_em.d01.nc` as well as `ncview geo_em.d01.nc`.

## Ungrib from global model outputs to intermediate file
**Ungrid** converts the grid-formatted input dataset to the WRF intermediate format by extracting meteorological fields from GRIB-formatted files. Previously, you had to define the `Vtable` file, which can vary depending on the meteorological data to be extracted. For example, if the meteorological data comes from GFS, you could do the following:


```
cp ungrib/Variable_tables/Vtable.GFS Vtable
./link_grib.csh ~/projects/wrf_aulas/data/dados_ext/gdas1.fnl0p25.20180*
./ungrib.exe
```

After this, files named starting with `FILE:` are created. These are the converted WRF intermediate format files. If you would like to view their content, you can use the program `rd_intermediate.exe`. Type on the terminal the following:

```
util/rd_intermediate.exe FILE:2018-04-25_00
```

This will give you detailed information on what is inside this intermediate file.

## Metgrid
**Metgrid** processes the WRF data and interpolates them horizontally. It then prepares the data for later use by WRF.

```
./metgrid.exe
```

After running this, you will see files named starting with `met_em` in netCDF format.

# WRF running
**What does `real.exe` actually do?**
It creates and prepares our data exactly as wrf.exe needs it. It will use the met_em* files that you created using `metgrid.exe` to achieve that.

**What does `wrf.exe` do?**
It will make the simulation for you based on the experiment design you created. In WRF, it is recommended that you run it using a `6*dx` (dx in kilometers) as a timestep or less for the model to become stable (see the Courant–Friedrichs–Lewy condition in numerical modeling, https://www.simscale.com/blog/cfl-condition/).
