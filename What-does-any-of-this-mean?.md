The Shiny dashboard app might confuse new users, especially those who might not have any prior knowledge about microbiology or statistics, and the information it provides might not seem important at first. But every detail matters, so it's crucial to understand what's happening! Using examples from a set of fake data we may be able fully understand whats actually going on when we perform these tests. 

# Hogwarts Data 

## Getting Started 
For this explanation, we will be using a for-fun Hogwarts set of data! This is a fake scenario modelled to be very similar to the data you will be analyzing. 

*Click [here](https://github.com/nikkinad/Tutorial/blob/main/Hogwarts%20data%20fun.zip) to download the dataset for yourself to play along and learn.* 


### Background
In this scenario, you go to school at the Hogwarts School of Witchcraft and Wizardry. 

![image](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExMmdldGdod3dlZHd6emV2aTMycGszNm85azA1NDNqZ3A5dWd5MTV4NyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/13eD01wPr7iiTC/giphy.gif)

You started learning about gut microbiomes, and wanted to learn about the differences in gut microbiomes around your school. You wondered what variables contribute to diversity and composition of gut microbiomes among students. 

To start your experiment, you took random samples from 51 different students across campus. You went to 4 different classes (Potions, Defences Against the Dark Arts, Divination, & Care of Magical Creatures) and randomly sampled people from these classes, all from the same year of studies. 

You recorded these students' house and their O.W.L scores. At Hogwarts, all students live in houses, which are similar to university dorms. Students are separated into 4 different houses, Hufflepuff, Slytherin, Ravenclaw, and Gryffindor. O.W.L is a test similar to an SAT tests, and you get a mark depending on how well you do. 

Following that, you sent the samples to us where we performed the [DNA amplicon sequencing](). We sent the data back to you, where you then will use the data in the Shiny app to analyze the composition of Hogwarts' microbiome composition. 

### App Description

After uploading the 3 parts of Hogwarts Data (the asv, the metadata and the taxonomy) into the Shiny app, we're ready to start the analyses.

<img width="1194" alt="Screen Shot 2024-02-28 at 11 13 25 PM" src="https://github.com/nikkinad/Tutorial/assets/156600327/6b420054-8d2d-48f4-a03a-aa40ae6b08f4">

## Community-Wide PPCA test
Our first test is the community-wide PPCA test. Read more about PPCA tests and why/how there are used here: 

[What is a PPCA test?](https://github.com/nikkinad/Tutorial/wiki/What-is-a-PPCA-test%3F) 

### Using the app: 

**a.** Click on the dropdown menu on the left (highlighted by the yellow box in the image above). You can choose any variable to filter by. This changes the filter category, this is not important for this analysis, but will become important later on. 

**b.** Notice the second dropdown menu in the middle of the page. This controls the plotting variable. The variable selected will affect how our graphs will look. Select **sample_id** to start. 

**c.** Push the `Plot Samples` and `Plot taxa/function` buttons (highlighted in blue on the image), and wait until the plots load. 

The plot shows us the data in a simple way. PPCA takes our super huge dataset with so many different pieces of information and simplifies them and puts them into categories. When we look at the plot we are comparing two of these categories, and how different they are from each other (or otherwise known as the *variance*). One variable on the plot tells us about the first big group, and the other variable tells us about the second big group. The spread of these variables shows us how different our data points are from each other within the groups. So, if the spread is big, it means the data points in that group are very different from each other. If the spread is small, it means they are more similar to each other.

<img width="1165" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/e4ed68cc-7777-44d0-a2d4-86c66cc05a34">

<details>
  <summary>Wow, so fancy</summary>
  <b>WOW, SO BOLD</b>
</details>


Start by watching [this](https://www.youtube.com/watch?v=HMOI_lkzW08) video from StatQuest with Josh Starmer. 





