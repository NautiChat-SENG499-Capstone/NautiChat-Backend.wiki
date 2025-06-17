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
1. Do you have any temperature data in Cambridge Bay?  

Sample Output:
`I can use the Ocean Networks Canada API to retrieve temperature data from the Cambridge Bay Observatory. 

Using the API, I found that the ASL Shallow Water Ice Profiler (SWIP) at the Cambridge Bay Observatory measures temperature, among other parameters.

Here is a sample of the temperature data from the SWIP:

| Date | Temperature (°C) |
| --- | --- |
| 2017-09-14 00:00:00 | -1.5 |
| 2017-09-15 00:00:00 | -1.2 |
| 2017-09-16 00:00:00 | -1.1 |
| ... | ... |

Please note that the data is not available after 2017-2018, as mentioned in the previous information.

If you would like to retrieve more data or specific data ranges, I can use the API to fetch it for you.`

2. What instruments are on the Cambridge Bay observatory?
3. Are there any sensors that help measure ocean acidification?
4. Can I find out about ice thickness from the observatory?
5. What weather sensors are there on the Cambridge Bay observatory?
6. What is the time range of available oxygen data?
7. Is there an ADCP on the Cambridge Bay observatory?
8. As a biologist, can I use the observatory to find out about chlorophyll?
9. (Not yet implemented) What devices were deployed during the summer of 2016?
10. (Not yet implemented) How many instruments are currently collecting data on the Cambridge Bay coastal community observatory?
