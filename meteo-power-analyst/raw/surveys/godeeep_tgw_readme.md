# Hourly Wind and Solar Generation Profiles at 1/8th Degree Resolution

This dataset uses regional atmospheric climate model output to simulate wind and solar power generation across the entire contiguous US. This data is particularly useful for obtaining power production profiles at new locations or locations where only short records exist, or to study climate change impacts. We assume that a generic power plant exists at each grid cell and model the power output for solar at the surface and wind at 80, 100 and 125 meter hub heights. The data consists of a historical period 1980-2022 and several future scenarios that extend from 2020-2099.

* Code: [https://github.com/GODEEEP/tgw-gen/](https://github.com/GODEEEP/tgw-gen/)
* Underlying climate data and description of the future scenarios: [https://tgw-data.msdlive.org/](https://tgw-data.msdlive.org/)
* The NREL reV model was used to produce these profiles: [https://github.com/NREL/reV](https://github.com/NREL/reV)

## Data

The dataset consists of a series of netcdf files, one per year, grouped together based on resource type, climate scenario, and year range. The data is available as capacity factors which can be scaled to any desired plant size.

Please see the data directory below to find the appropriate record for your purposes.

* solar
  * historical
	  * [solar historical 1980-2022](https://doi.org/10.5281/zenodo.10138040)
  * rcp45cooler
     * [solar rcp45cooler 2020-2059](https://doi.org/10.5281/zenodo.10138850)
     * [solar rcp45cooler 2060-2099](https://doi.org/10.5281/zenodo.10139076)
  * rcp45hotter
     * [solar rcp45hotter 2020-2059](https://doi.org/10.5281/zenodo.10139819)
     * [solar rcp45hotter 2060-2099](https://doi.org/10.5281/zenodo.10139994)
  * rcp85cooler
     * [solar rcp85cooler 2020-2059](https://doi.org/10.5281/zenodo.10140410)
     * [solar rcp85cooler 2060-2099](https://doi.org/10.5281/zenodo.10140517)
  * rcp85hotter
     * [solar rcp85hotter 2020-2059](https://doi.org/10.5281/zenodo.10140685)
     * [solar rcp85hotter 2060-2099](https://doi.org/10.5281/zenodo.10140758)
* wind
  * historical
     * 80 meter
         * [wind 80m historical 1980-2000](https://doi.org/10.5281/zenodo.10182689)
         * [wind 80m historical 2001-2022](https://doi.org/10.5281/zenodo.10182848)
     * 100 meter
         * [wind 100m historical 1980-2000](https://doi.org/10.5281/zenodo.10143911)
         * [wind 100m historical 2001-2022](https://doi.org/10.5281/zenodo.10144158)
     * 125 meter
         * [wind 125m historical 1980-2000](https://doi.org/10.5281/zenodo.10161120)
         * [wind 125m historical 2001-2022](https://doi.org/10.5281/zenodo.10161276)
  * rcp45cooler
     * 80 meter
         * [wind 80m rcp45cooler 2020-2039](https://doi.org/10.5281/zenodo.10183152)
         * [wind 80m rcp45cooler 2040-2059](https://doi.org/10.5281/zenodo.10183308)
         * [wind 80m rcp45cooler 2060-2079](https://doi.org/10.5281/zenodo.10183360)
         * [wind 80m rcp45cooler 2080-2099](https://doi.org/10.5281/zenodo.10192154)
     * 100 meter
         * [wind 100m rcp45cooler 2020-2039](https://doi.org/10.5281/zenodo.10145097)
         * [wind 100m rcp45cooler 2040-2059](https://doi.org/10.5281/zenodo.10145630)
         * [wind 100m rcp45cooler 2060-2079](https://doi.org/10.5281/zenodo.10145720)
         * [wind 100m rcp45cooler 2080-2099](https://doi.org/10.5281/zenodo.10145987)
     * 125 meter
         * [wind 125m rcp45cooler 2020-2039](https://doi.org/10.5281/zenodo.10161377)
         * [wind 125m rcp45cooler 2040-2059](https://doi.org/10.5281/zenodo.10161494)
         * [wind 125m rcp45cooler 2060-2079](https://doi.org/10.5281/zenodo.10161683)
         * [wind 125m rcp45cooler 2080-2099](https://doi.org/10.5281/zenodo.10162136)
  * rcp45hotter
     * 80 meter
         * [wind 80m rcp45hotter 2020-2039](https://doi.org/10.5281/zenodo.10193740)
         * [wind 80m rcp45hotter 2040-2059](https://doi.org/10.5281/zenodo.10198849)
         * [wind 80m rcp45hotter 2060-2079](https://doi.org/10.5281/zenodo.10198912)
         * [wind 80m rcp45hotter 2080-2099](https://doi.org/10.5281/zenodo.10198962)
     * 100 meter
         * [wind 100m rcp45hotter 2020-2039](https://doi.org/10.5281/zenodo.10146056)
         * [wind 100m rcp45hotter 2040-2059](https://doi.org/10.5281/zenodo.10146108)
         * [wind 100m rcp45hotter 2060-2079](https://doi.org/10.5281/zenodo.10146118)
         * [wind 100m rcp45hotter 2080-2099](https://doi.org/10.5281/zenodo.10146159)
     * 125 meter
         * [wind 125m rcp45hotter 2020-2039](https://doi.org/10.5281/zenodo.10162368)
         * [wind 125m rcp45hotter 2040-2059](https://doi.org/10.5281/zenodo.10162463)
         * [wind 125m rcp45hotter 2060-2079](https://doi.org/10.5281/zenodo.10162561)
         * [wind 125m rcp45hotter 2080-2099](https://doi.org/10.5281/zenodo.10162689)
  * rcp85cooler
     * 80 meter
         * [wind 80m rcp85cooler 2020-2039](https://doi.org/10.5281/zenodo.10199074)
         * [wind 80m rcp85cooler 2040-2059](https://doi.org/10.5281/zenodo.10199103)
         * [wind 80m rcp85cooler 2060-2079](https://doi.org/10.5281/zenodo.10199362)
         * [wind 80m rcp85cooler 2080-2099](https://doi.org/10.5281/zenodo.10199411)
     * 100 meter
         * [wind 100m rcp85cooler 2020-2039](https://doi.org/10.5281/zenodo.10146346)
         * [wind 100m rcp85cooler 2040-2059](https://doi.org/10.5281/zenodo.10150299)
         * [wind 100m rcp85cooler 2060-2079](https://doi.org/10.5281/zenodo.10152763)
         * [wind 100m rcp85cooler 2080-2099](https://doi.org/10.5281/zenodo.10152830)
     * 125 meter
         * [wind 125m rcp85cooler 2020-2039](https://doi.org/10.5281/zenodo.10162728)
         * [wind 125m rcp85cooler 2040-2059](https://doi.org/10.5281/zenodo.10163251)
         * [wind 125m rcp85cooler 2060-2079](https://doi.org/10.5281/zenodo.10171504)
         * [wind 125m rcp85cooler 2080-2099](https://doi.org/10.5281/zenodo.10178654)
  * rcp85hotter
     * 80 meter
         * [wind 80m rcp85hotter 2020-2039](https://doi.org/10.5281/zenodo.10199444)
         * [wind 80m rcp85hotter 2040-2059](https://doi.org/10.5281/zenodo.10199543)
         * [wind 80m rcp85hotter 2060-2079](https://doi.org/10.5281/zenodo.10199587)
         * [wind 80m rcp85hotter 2080-2099](https://doi.org/10.5281/zenodo.10199638)
     * 100 meter
         * [wind 100m rcp85hotter 2020-2039](https://doi.org/10.5281/zenodo.10152864)
         * [wind 100m rcp85hotter 2040-2059](https://doi.org/10.5281/zenodo.10152945)
         * [wind 100m rcp85hotter 2060-2079](https://doi.org/10.5281/zenodo.10160579)
         * [wind 100m rcp85hotter 2080-2099](https://doi.org/10.5281/zenodo.10160776)
     * 125 meter
         * [wind 125m rcp85hotter 2020-2039](https://doi.org/10.5281/zenodo.10182205)
         * [wind 125m rcp85hotter 2040-2059](https://doi.org/10.5281/zenodo.10182349)
         * [wind 125m rcp85hotter 2060-2079](https://doi.org/10.5281/zenodo.10182514)
         * [wind 125m rcp85hotter 2080-2099](https://doi.org/10.5281/zenodo.10182574)



This research was supported by the [Grid Operations, Decarbonization, Environmental and Energy Equity Platform (GODEEEP)](https://godeeep.pnnl.gov) Investment, under the Laboratory Directed Research and Development (LDRD) Program at Pacific Northwest National Laboratory (PNNL).

PNNL is a multi-program national laboratory operated for the U.S. Department of Energy (DOE) by Battelle Memorial Institute under Contract No. DE-AC05-76RL01830.