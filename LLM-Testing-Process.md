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
You're asking if we have any temperature data available for Cambridge Bay.

We do have temperature data for Cambridge Bay. Here's a summary of the air temperature statistics for Cambridge Bay on the day of 2025-07-22:

| Measurement               | Time                      | Temperature (°C) |
|---------------------------|---------------------------|----------------------------|
|    Minimum                |    2025-07-22 00:00:00    | 5.84                      |
|    Maximum                |    2025-07-22 23:59:59    | 7.55                      |
|    Average                |                           | 6.78                      |

This data represents the air temperature recorded at Cambridge Bay on July 22, 2025. The minimum temperature was 5.84°C, the maximum temperature was 7.55°C, and the average temperature was 6.78°C.

Is there anything else I can help you with?

### 2. What instruments are on the Cambridge Bay observatory?

_Sample Output:_  
You're asking about the instruments on the Cambridge Bay observatory. The Cambridge Bay observatory has several instruments, including:

1. CTD (Conductivity, Temperature, and Depth) sensor
2. Oxygen sensor
3. Fluorometer
4. Turbidity sensor
5. Hydrophone
6. Underwater camera
7. Ice profiler
8. Weather station (including air temperature, wind chill temperature, humidity, global radiation, wind speed, wind direction, air pressure, and air density)       
9. AIS (Automatic Identification System) receiver
10. Lufft and Davis weather sites (tracking weather data)
11. Acoustic Doppler Current Profiler (ADCP)
12. Sediment traps
13. Secchi disk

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
OR:  
Based on the data provided, the mean temperature in Cambridge Bay on this day last year (June 23, 2024) was approximately 6.43°C.  
OR:  
Based on the data, the air temperature stats at Cambridge on this day last year (2024-06-24) are:

- Minimum temperature: 5.89°C
- Maximum temperature: 7.08°C
- Mean temperature: 6.48°C
- Number of samples: 1440

The temperature in Cambridge Bay on this day last year was around 6.43°C, with a minimum temperature of 5.89°C and a maximum temperature of 7.15°C.

### 2. Can you give me an example of 24 hours of oxygen data?

_Sample Output:_  
Here is an example of 24 hours of oxygen data:

| Time | Oxygen (ml/l) |
| --- | --- |
| 00:30 | 9.00 |
| 01:30 | 8.94 |
| 02:30 | 8.89 |
| 03:30 | 8.90 |
| 04:30 | 8.94 |
| 05:30 | 8.93 |
| 06:30 | 8.96 |
| 07:30 | 8.96 |
| 08:30 | 8.94 |
| 09:30 | 8.95 |
| 10:30 | 8.96 |
| 11:30 | 8.96 |
| 12:30 | 8.96 |
| 13:30 | 8.93 |
| 14:30 | 8.93 |
| 15:30 | 8.94 |
| 16:30 | 8.96 |
| 17:30 | 8.98 |
| 18:30 | 8.95 |
| 19:30 | 8.96 |
| 20:30 | 9.00 |
| 21:30 | 9.01 |
| 22:30 | 9.08 |
| 23:30 | 9.02 |

### 3. How windy was it at noon on March 1 in Cambridge Bay?

_Sample Output:_  
Based on the provided data, the wind speed at noon on March 1 in Cambridge Bay was approximately 0.77 m/s.

__other same output:__
Based on the data, it was approximately 2.8 km/h (0.7666 m/s) windy at noon on March 1 in Cambridge Bay.


### 4.  How thick was the ice in February this year?  

_Sample Output:_  
The average ice thickness from February 1st to February 28th this year was approximately 1.12 meters.

## Scalar Data Request

### 1. i want to request scalar depth data from the NAV device at CBYDS from august 18th 2015 to august 19th 2015

You want to request scalar depth data from the Navigation (NAV) device located at Cambridge Bay (CBYDS) for the time period of August 18th, 2015, to August 19th, 2015.

Here is the data you requested:

| Time                      | Depth (m) |
|---------------------------|------------|
| 2015-08-19 20:25:33       | -0.3962448 |
| 2015-08-19 20:54:00       | 2.532919   |

Minimum/Maximum/Average data for the requested time period:

| Measurement               | Time                      | Depth (m) |
|---------------------------|---------------------------|------------|
|    Minimum                | 2015-08-19 20:25:33      | -0.3962448|
|    Maximum                | 2015-08-19 20:54:00      | 2.532919  |
|    Average                |                           | 1.333938  |

Please note that the data is provided in meters (m) and the time is in the format `YYYY-MM-DD HH:MM:SS`.


### 2. i want to request scalar depth data from the NAV device at CBYDS from august 1st 2015 to august 2nd 2015

Device was not deployed during the requested period. Here are the periods that NAV at CBYDS has been deployed:
Begin: August 14, 2015 at 12:00AM, End: September 1, 2015 at 12:00AM


### 3. i want to request scalar depth data from the NAV device at CBYDS from august 15th 2015 to august 16th 2015

There is no scalar data at NAV at Cambridge Bay with location code: CBYDS from August 15, 2015 at 12:00AM to August 16, 2015 at 11:59PM.


### 4. i want scalar data

Hey! It looks like you are requesting scalar data! I don't have any parameters so far. I still need you to please provide the following missing parameters so I can complete the scalar data request: deviceCategoryCode, dateFrom, dateTo, locationCode, propertyCode. Thank you!

### 5. i want scalar FLUOROMETER data

Hey! It looks like you are requesting scalar data! So far I have the following parameters: deviceCategoryCode. However, I still need you to please provide the following missing parameters so I can complete the scalar data request: dateFrom, dateTo, locationCode, propertyCode. Thank you!
