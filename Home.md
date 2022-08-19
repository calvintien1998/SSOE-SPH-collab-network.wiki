Welcome to the networking collaboration wiki!

# Introduction and Background

## Project Introduction
In this project, we will focus on interactions of co-authorship between School of Public Health (SPH) and Swanson School of Engineering (SSOE) at University of Pittsburgh. The data source will be scraped from D-scholarship at Pitt.

The concept of co-authorship is the main theme of this project. When two authors co-create and edit the same paper, they can represent network interactions. If each author or a unit represents a node, a collection of nodes with interactions forms a community. I plan to analyze the publication community of these two schools, using parameters such as number of papers, year, and authorship.

The main purpose of this project is to create the networking graph between these two schools. These graphs represent the relationship of author interactions for every year. It helps the school understand every status from the D-scholarship at Pitt.



### 1. Rank the number of papers (University of Pittsburgh)
![Screen Shot 2022-08-11 at 5 49 15 AM](https://user-images.githubusercontent.com/97366743/184108125-4c827464-05e4-4131-9074-222b1e134c03.png)
![Screen Shot 2022-08-11 at 5 49 54 AM](https://user-images.githubusercontent.com/97366743/184108167-96776756-1b06-4062-8fd9-eabb7640fb10.png)

This ranking list shows that all the schools at the University of Pittsburgh. The ranking is based on the number of published papers.






### 2. Plot the distribution of number of papers by university, year.(University of Pittsburgh)
![Screen Shot 2022-08-11 at 2 51 00 PM](https://user-images.githubusercontent.com/97366743/184216992-7387d5e8-3a62-42b2-8d3c-739cb8e94b79.png)

This distribution is based on the paper's public year and the number of papers. The x-axis is represented the public year and the y-axis has represented the paper of number.




## Method

This time, we will use web crawling (Beautiful soup, requests) to collect data and build up the new dataset in Python. The data source is D-scholarship's records from 1957 to 2022. Currently, we have 24,635 paper records. According to the collected data, year, author, and paper name will be utilized to make statistical charts.
 
Use the data captured by web crawlers to create a data set and make statistical analysis ranking charts. Classification and groups to organize and classify huge data. Ranking through charts and plotting the distribution.






