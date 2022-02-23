A stocktake of relevant datasets was undertaken in April 2021 (see [spreadsheet](https://docs.google.com/spreadsheets/d/1gDlvRsg8OjiiTi2KKs4le9STxg_iCvBGLvRd33LDfq8/edit?usp=sharing)).

We're also collecting survey responses at: https://forms.gle/4BiXS3wtEPAwCgA6A

Below is a tentative list of datasets to be included in the collection
(stored at `/g/data/ia39` unless otherwise stated in italics).
Many are partial as opposed to complete replicas.

We might need to consider the [CREATE-IP](https://esgf-node.llnl.gov/projects/create-ip/) version of some of these datasets as well.

### Australian

| Dataset | NCI project | Available timescales |
| ---     | ---         | ---                  |
| BARRA | ma05, cj37 |   |
| AGCD | zv2 |  |
| ANU Climate 2.0 | gh70 |  | 
| Bluelink Ocean Reanalysis | gb6 |  |

### Reanalysis

Atmosphere:
| Dataset | Realm | NCI project | Available timescales |
| ---     | ---   | ---         | ---                  |
| [Twentieth Century Reanalysis (20CR)](https://psl.noaa.gov/data/20thC_Rean/) | Atmosphere |  | 3hr, day, mon (1836-2015) |
| [Japanese 55-year Reanalysis (JRA-55)](https://jra.kishou.go.jp/JRA-55/index_en.html) | Atmosphere |  | 3hr, 6hr, day, mon (1958-present) |
| [Modern Era Retrospective-Analysis for Research and Applications (MERRA2)](https://gmao.gsfc.nasa.gov/reanalysis/MERRA-2/) | Atmosphere |  | 1hr, 3hr, 6hr, day, mon (1980-present) |
| ERA-Interim | Atmosphere | ub4 |  |
| ERA5 | Atmosphere | zz93, rt52 (may need to store fields that NCI won't support in ia39) |  |
| [Climate Forecast System Reanalysis (CFSR)](https://cfs.ncep.noaa.gov/cfsr/) | Coupled |  |  |
| [ECMWF Ocean Reanalysis System (ORAS5)](https://www.ecmwf.int/en/research/climate-reanalysis/ocean-reanalysis) | Ocean |  |  |
| Copernicus Marine Environment Monitoring Service (CMEMS) reanalysis | Ocean |  |  |
| [Simple Ocean Data Assimilation (SODA)](https://www.soda.umd.edu/) | Ocean |  |  |
| Copernicus Marine Environment Monitoring Service (CMEMS) sea level | Sea level |  |  |

### Precipitation

| Dataset | NCI project | Available timescales |
| ---     | ---         | ---                  |
| [CPC Merged Analysis of Precipitation (CMAP)](https://www.cpc.ncep.noaa.gov/products/global_precip/html/wpage.cmap.html) |  | mon, pentad (1979-present) |
| [Frequent Rainfall Observations on GridS (FROGS)](https://frogs.prod.lamp.cnrs.fr/) |  | day |
| [NOAA CPC Morphing Technique (CMORPH) precipitation](https://www.cpc.ncep.noaa.gov/products/janowiak/cmorph_description.html) |  | 30min, 3hr, day (2003 - present) |
| [Global Precipitation Climatology Centre (GPCC)](https://www.dwd.de/EN/ourservices/gpcc/gpcc.html) |  | mon (1891-2019), day (1982-2019) |
| [Global Precipitation Climatology Project (GPCP)](https://www.ncei.noaa.gov/products/climate-data-records/precipitation-gpcp-daily) |  | day (1996-present), mon |
| [Integrated Multi-satellitE Retrievals for GPM (GPM-IMERGE)](http://climate-cms.wikis.unsw.edu.au/GPM-IMERG) |  |  |
| Global Sub-Daily Rainfall Dataset (GSDR) |  |  |

### Surface (land) temperature

| Dataset | NCI project | Available timescales |
| ---     | ---         | ---                  |
| [CRUTEM](https://crudata.uea.ac.uk/cru/data//temperature/) |  |  |
| [HadGHCND](https://www.metoffice.gov.uk/hadobs/hadghcnd/) |  |  |

### Clouds

| Dataset | NCI project | Available timescales |
| ---     | ---         | ---                  |
| [Clouds and the Earth’s Radiant Energy System (CERES)](https://ceres.larc.nasa.gov/data/) |  |  |
| [International Satellite Cloud Climatology Project (ISCCP)](https://isccp.giss.nasa.gov/) |  |  |

### Large ensembles

| Dataset | NCI project | Available timescales |
| ---     | ---         | ---                  |
| [C20C+ Detection and Attribution Project](https://portal.nersc.gov/c20c/) |  |  |
| [CESM Large Ensemble Community Project](https://www.cesm.ucar.edu/projects/community-projects/LENS/) |  |  |

### Others

| Dataset | NCI project | Available timescales |
| ---     | ---         | ---                  |
| [CLIMDEX](https://www.climdex.org/) |  |  |
| [Hadley Centre Sea Ice and Sea Surface Temperature data set (HadISST)](https://www.metoffice.gov.uk/hadobs/hadisst/) |  |  | 
| [Global Historical Climatology Network](https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily) (GHCNd) |  |  |
