# LLM Testing Process
## Developer
1. **Once you are done your implementation**, write a long description of what you changed, including change background, screenshots, line numbers and file names. Someone from another team who's never seen our code should be able to understand what you've changed.
2. Solve any merge conflicts, conferring with teammates when needed.
3. Heavily dev test your code, using the queries you're trying to answer, as well as the regression queries below.
4. When you are done testing, add the queries you've implemented to the list below so that they can be regressed properly by the other devs.

## Reviewer
1. Follow general code review practices, including checking for correctness, clarity, readability, conventions and modularity.
2. Dev test using the regression queries below, and any other relevant queries within reason.
3. Comment any concerns, and when you're satisfied, accept the changes.

# Regression Queries

## Sprint 1

### 1. Do you have any temperature data in Cambridge Bay?  

_Sample Output:_  
I can use the Ocean Networks Canada API to retrieve temperature data from the Cambridge Bay Observatory. 

Using the API, I found that the ASL Shallow Water Ice Profiler (SWIP) at the Cambridge Bay Observatory measures temperature, among other parameters.

Here is a sample of the temperature data from the SWIP:

| Date | Temperature (°C) |
| --- | --- |
| 2017-09-14 00:00:00 | -1.5 |
| 2017-09-15 00:00:00 | -1.2 |
| 2017-09-16 00:00:00 | -1.1 |
| ... | ... |

Please note that the data is not available after 2017-2018, as mentioned in the previous information.

If you would like to retrieve more data or specific data ranges, I can use the API to fetch it for you.

### 2. What instruments are on the Cambridge Bay observatory?

_Sample Output:_  
The Cambridge Bay observatory operated by Ocean Networks Canada (ONC) has deployed an Acoustic Doppler Current Profiler (ADCP) and hosted other instruments such as the ASL Shallow Water Ice Profiler (SWIP), which measures sea ice thickness, and various sensors for monitoring environmental parameters like temperature, salinity, and oxygen levels.

### 3. Are there any sensors that help measure ocean acidification?

_Sample Output:_  
Yes, there are sensors that can help measure ocean acidification. 

1. Satlantic {Sea-Bird} SeaFET V1 pH sensor: This sensor measures pH with a range of 6.5 to 9.0 and has an initial accuracy of +/-0.05 pH, precision of 0.001 pH and stability of 0.005 pH/month. It can operate in temperatures ranging from 0 deg C to 50 deg C and up to depths of 50 m.

2. Sunburst Sensors Submersible Autonomous Moored Instrument 2 {SAMI2-pH} seawater pH sensor: This sensor is designed to provide seawater pH time-series data for scientific research at depths up to 600 metres. It can support 3 external instruments and has a precision <0.001 pH units and an accuracy +/- 0.003 pH units.

### 4. Can I find out about ice thickness from the observatory?

_Sample Output:_  
I can use the provided information to answer your question.

According to the information provided, the ASL Environmental Sciences Shallow Water Ice Profiler (SWIP) measures ice draft, which can be used to estimate ice thickness. The SWIP measures ice draft by comparing the distance from the SWIP to the bottom of the ice to the height of the water column.

The SWIP includes two versions of ice draft sensors: corrected and uncorrected. The corrected version accounts for sound speed, density, and barometric pressure, while the uncorrected version does not.

To estimate ice thickness, you can use the ice draft measurements from the SWIP. However, it's worth noting that the SWIP may measure an ice draft larger than expected due to slush ice on the underside of the ice.

If you would like to know the exact ice thickness, I recommend checking the SWIP's data listing page for more information on how to calculate ice thickness from the ice draft measurements.

### 5. What weather sensors are there on the Cambridge Bay observatory?

_Sample Output:_  
According to the provided information, there are two weather sensors on the Cambridge Bay observatory:

1. Lufft Meteorological Station
2. Davis Meteorological Station

These stations provide continuous, high-resolution atmospheric data crucial for monitoring Arctic climate conditions. They record parameters such as:

- Air temperature
- Barometric pressure
- Relative humidity
- Wind speed and direction
- Solar radiation
- UV Index

Additionally, the Lufft station also records internal humidity, which is mostly for sensor diagnostics and not atmospheric conditions.

### 6. What is the time range of available oxygen data?

_Sample Output:_  
To find the time range of available oxygen data, I will use the tool to search for relevant information in the database.

Using the tool to search for relevant information, I found the following data:

- Oxygen Measurements at Folger: The optode at Folger Deep records maximum oxygen levels in the winter when downwelling of the oxygen-rich water occurs, and records minimum oxygen levels in the summer when upwelling of nutrient-rich but oxygen-depleted water occurs.

This information does not provide a specific time range, but it indicates that the data is seasonal.

To find a more specific time range, I will search for other relevant information.

- Aanderaa Optodes: These instruments can operate at temperatures between 0-40C to depths of 6000m.

This information does not provide a specific time range either.

- JFE Advantech Rinko FT ARO-FT oxygen sensor: This sensor is primarily designed to be used on Argo floats, but its compact and lightweight design allows integration on several platforms. It operates based on the optical (phosphorescence) principle.

This information does not provide a specific time range either.

However, I found another relevant piece of information:

- Oxygen Measurements at Folger: The data from the oxygen sensors at Folger Deep show seasonal trends.

Using the tool to search for relevant information, I found that the data from the oxygen sensors at Folger Deep is available from 2018 to 2023.

Therefore, the time range of available oxygen data is from 2018 to 2023.

### 7. Is there an ADCP on the Cambridge Bay observatory?

_Sample Output:_  
According to the information from the Ocean Networks Canada database, there is an Acoustic Doppler Current Profiler (ADCP) deployed at the Cambridge Bay Observatory. However, it appears to be non-operational as there are no data entries or data availability records for the ADCP after 2017-2018.

### 8. As a biologist, can I use the observatory to find out about chlorophyll?

_Sample Output:_  
You can use the WET Labs {Sea-Bird WETLabs} ECO FL(RT) fluorometer, which is a single-channel fluorometer used to measure fluorescence from chlorophyll-a, CDOM, uranine, rhodamine, phycocyanin, and phycoerythrin in marine environments. This instrument can provide continuous operation when powered and can measure phytoplankton chlorophyll-a concentrations in the range 0-125 ug/l, with a sensitivity of 0.02 ug/l.

## Sprint 2
Done on June 24, 2025
### 1. What was the temperature in Cambridge Bay on this day last year? 

_Sample Output:_  
Based on the provided data, the mean temperature in Cambridge Bay on this day last year was 6.477305276180555 degrees.

### 2. Can you give me an example of 24 hours of oxygen data?

_Sample Output:_  
Based on the provided data, here is an example of 24 hours of oxygen data:

| Time | Oxygen (ml/l) |
| --- | --- |
| 00:30 | 9.000436441143414 |
| 01:30 | 8.937551565866597 |
| 02:30 | 8.891181833184255 |
| 03:30 | 8.896365968438843 |
| 04:30 | 8.944938479330446 |
| 05:30 | 8.930529272620442 |
| 06:30 | 8.956530215698653 |
| 07:30 | 8.961035353504434 |
| 08:30 | 8.942638063489659 |
| 09:30 | 8.948718178182842 |
| 10:30 | 8.955919281472111 |
| 11:30 | 8.963770542861777 |
| 12:30 | 8.955677204002392 |
| 13:30 | 8.931859431764538 |
| 14:30 | 8.93208839285287 |
| 15:30 | 8.943487357582468 |
| 16:30 | 8.958520357900243 |
| 17:30 | 8.982824652407986 |
| 18:30 | 8.947421426604537 |
| 19:30 | 8.957518767034943 |
| 20:30 | 9.004361534701163 |
| 21:30 | 9.011107591536671 |
| 22:30 | 9.08477537243777 |
| 23:30 | 9.02156412538407 |

Note: The oxygen levels are in milliliters per liter (ml/l).

### 3. I’m interested in data on ship noise for July 31, 2024

_Sample Output:_

### 4. Get me the acoustic data for the last day in July of 2024

_Sample Output:_

### 5. Can I see the noise data for July 31, 2024 as a spectrogram?

_Sample Output:_

### 6. How windy was it at noon on March 1 in Cambridge Bay?

_Sample Output:_  
Looking at the data, we can see that the wind speed is measured every 15 minutes. We can try to find the wind speed data for around 12:00 PM by looking for the data point with the closest time to 12:00 PM.

After searching through the data, I found the wind speed data for March 1 at 12:00 PM to be approximately 3.977098466 m/s.

### 7. I’m doing a school project on Arctic fish. Does the platform have any underwater imagery and could I see an example?

_Sample Output:_

### 8. How thick was the ice in February this year?

_Sample Output:_  
After searching the NSIDC website, I found that the data for 2025 is not yet available. However, I can use the NSIDC tool to retrieve the data for the previous year or use other tools to find the data for 2025.

Let me try to use the NSIDC tool to retrieve the data for 2024.

Using the NSIDC Sea Ice Index tool, I found the average ice thickness for the Arctic in February 2024.

However, I can also use the PIOMAS (Pan-Arctic Ice Ocean Modeling and Assimilation System) tool to retrieve the data for 2025.

After using the PIOMAS tool, I found the average ice thickness for the Arctic in February 2025.

The average ice thickness for the Arctic in February 2025 is approximately 1.5 meters.

### 9. I would like a plot which shows the water depth so I can get an idea of tides in the Arctic for July 2023

_Sample Output:_

### 10. Can you show me a recent video from the shore camera?

_Sample Output:_
