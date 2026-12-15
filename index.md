Maps Relating Residential- and Vehicle-Associated Greenhouse Gas Emissions (Scopes 1 and 2, consumer-operational) to several characteristics for New Jersey and Middlesex County!
By: Ameya Majmudar
For: Command-Line GIS, Fall 2026
     Professor Will Payne, PhD

I used Sustainable Jersey's 2020 number for Community-Scale GHG Emissions, which has emissions due to domains including residential, commercial, industrial, and government
tabulated by municipality. Very cool and innovative dataset, hopefully we see updates soon. The dataset was originally in Excel format; I converted to CSV, then dataframe once imported, then performed a spatial join between the NJ municipalities shapefile and the converted dataset. For one of the static maps, I joined this with the Census' median income data, and for the interactive map, I joined it with the Census' units-by-structure data. =

First, mapping Residential GHG emissions versus income for the state:
<img src="./emissions_and_income(1).png"
     alt="Residential emissions and income"
     style="max-width: 100%; height: auto;">

Second, the relation of Vehicle GHG Emissions and a "Library" metric for municipality walkability for Middlesex County. This map involved a network analysis then a difference analysis. I used these because libraries are an example of an "internal civic center", which meets certain needs that are largely internal or community-scale. This is largely because while I'm interested in public transit connectability and non-car transportation in general in order to minimize greenhouse gas emissions, I'm also interested to some extent in the relocalizing of economy in order to benefit socio-ecological stability as opposed to greening productive capacity, or the green capitalist approach, which works against multiscalar economic (writ large) decision making and therefore is likely to miss local metabolisms with respect to the relation between productive economy, social reproduction, and ecological activities. Therefore low-carbon access to local needs is my area of interest. Libraries are a "good" indicator of this per Prof Payne's suggestion, in the absence of a more comprehensive basket of goods.

The approach is to find how much of a muni the 15-minute walkable buffer from the library covers as a percentage using a combination of network analysis and a difference operation, then relate this quantity to VMT GHGs on a per-muni basis, and map that relation.:
<img src="./emissions_and_walkability(1).png"
     alt="Vehicle emissions and walkability"
     style="max-width: 100%; height: auto;">
     
Third, an interactive map exploring the NJ municipalities relative proportions of housing units by structure in which they're housed, as a measure both of density
and of physical heating efficiency of the unit (generally speaking, an apartment will have less heat loss than an equivalent detached house because many of its surfaces are shared with other heated units. I'm also mapping both residential (natural gas+electricity) emissions and vehicle emissions. I think it's a pretty rich map as a result:
<iframe src="emissions_and_units(3).html" height="855" width="95%"></iframe>

AI Disclosure: Used fairly extensively for formatting output but close to exclusively for the brute force legend and positioning stuff. Used in 2-3 places for debugging as well.
