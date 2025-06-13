# LLM Testing Process
## Developer
1. ******Before beginning your task******, write yourself some requirements in Gherkin, and put them in the corresponding JIRA ticket, so that the tester has some reference as to what you're specifically trying to accomplish.

eg. I'm trying to implement a function that responds to the query: Is there an ADCP at Cambridge Bay?

******GIVEN****** I am using the LLM  
******WHEN****** I ask the LLM 'Is there an ADCP at Cambridge Bay?'  
******THEN****** the LLM responds correctly to the query.  

2. Link the JIRA ticket in the GitHub pull request.
3. **Once you are done your implementation**, write a long description of what you changed, including change background, screenshots, line numbers and file names. Someone from another team who's never seen our code should be able to understand what you've changed.
4. Solve any merge conflicts, conferring with teammates when needed.
5. Heavily dev test your code, using the queries you're trying to answer, as well as the regression queries below.
6. When you are done testing, add the queries you've implemented to the list below so that they can be regressed properly by the other devs.

## Reviewer
1. Follow general code review practices, including checking for correctness, clarity, readability, conventions and modularity.
2. Dev test using the regression queries below, and any other relevant queries within reason.
3. Comment any concerns, and when you're satisfied, accept the changes.

# Regression Queries
1. Do you have any temperature data in Cambridge Bay?
2. What instruments are on the Cambridge Bay observatory?
3. Are there any sensors that help measure ocean acidification?
4. Can I find out about ice thickness from the observatory?
5. What weather sensors are there on the Cambridge Bay observatory?
6. What is the time range of available oxygen data?
7. Is there an ADCP on the Cambridge Bay observatory?
8. As a biologist, can I use the observatory to find out about chlorophyll?
9. What devices were deployed during the summer of 2016?
10. How many instruments are currently collecting data on the Cambridge Bay coastal community observatory?
