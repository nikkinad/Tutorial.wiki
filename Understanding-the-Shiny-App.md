# What does any of this mean?

The Shiny dashboard app might confuse new users, especially those who might not have any prior knowledge about microbiology or statistics, and the information it provides might not seem important at first. But every detail matters, so it's crucial to understand what's happening! Using examples from a set of fake data we may be able fully understand whats actually going on when we perform these tests. 

# Getting Started 
For this explanation, we will be using a for-fun Hogwarts set of data! This is a fake scenario modelled to be very similar to the data you will be analyzing. 

*Click [here](https://github.com/nikkinad/Tutorial/blob/main/Hogwarts%20data%20fun.zip) to download the dataset for yourself to play along and learn.* 

## Background
In this scenario, you go to school at the Hogwarts School of Witchcraft and Wizardry. You started learning about gut microbiomes, and wanted to learn about the differences in gut microbiomes around your school. You wondered what variables contribute to diversity and composition of gut microbiomes among students. 

To start your experiment, you took random samples from 51 different students across campus. You went to 4 different classes (Potions, Defences Against the Dark Arts, Divination, & Care of Magical Creatures) and randomly sampled people from these classes, all from the same year of studies. 

You recorded these students' house and their O.W.L scores. At Hogwarts, all students live in houses, which are similar to university dorms. Students are separated into 4 different houses, Hufflepuff, Slytherin, Ravenclaw, and Gryffindor. O.W.L is a test similar to an SAT tests, and you get a mark depending on how well you do. 

Following that, you sent the samples to us where we performed the [DNA amplicon sequencing](). We sent the data back to you, where you then will use the data in the Shiny app to analyze the composition of Hogwarts' microbiome composition. 

# Using the App

Make sure you have the [application](https://watermath.shinyapps.io/NGS_dashboard/) open and ready. After uploading the 3 parts of Hogwarts Data (the asv, the metadata and the taxonomy) into the Shiny app [(how do I do that?)](https://github.com/nikkinad/Tutorial/wiki/Computational-Background), we're ready to start the analyses.

## Community-Wide PPCA test
Our first test is the community-wide PPCA test. Read more about PPCA tests and why/how there are used [here](https://github.com/nikkinad/Tutorial/wiki/What-is-a-PPCA-test%3F). 

<img width="1194" alt="Screen Shot 2024-02-28 at 11 13 25 PM" src="https://github.com/nikkinad/Tutorial/assets/156600327/6b420054-8d2d-48f4-a03a-aa40ae6b08f4">

**a.** Click on the dropdown menu on the left (highlighted by the yellow box in the image above). You can choose any variable to filter by. This changes the filter category, this is not important for this analysis, but will become important later on. 

**b.** Notice the second dropdown menu in the middle of the page. This controls the plotting variable. The variable selected will affect how our graphs will look. Select **sample_id** to start. 

**c.** Push the **`Plot Samples`** and **`Plot taxa/function`** buttons (highlighted in blue on the image above), and wait until the plots load. 

**d.** Now you've just completed your first diversity test! What do you see?

This kind of plot shows us the data in a simple way. As you learnt, PPCA takes our massive dataset with so many different pieces of information and simplifies them and puts them into categories. When we look at the plot we are comparing two of these categories, and how different they are from each other (or otherwise known as the *variance*). One variable on the plot tells us about the category, and the other variable tells us about the second category. The spread of these variables shows us how different our data points are from each other within the groups. So, if the spread is big, it means the data points in that group are very different from each other. If the spread is small, it means they are more similar to each other.

## Sample_ID

After clicking the **`Plot Samples`** and **`Plot taxa/function`** buttons, filtered under **`sample_id`** you should have produced a plot similar to this one: 


<img width="900" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/e4ed68cc-7777-44d0-a2d4-86c66cc05a34">

### _Try to answer the following questions based on the plot, and then click to see the answer and see if your answer lines up!_

<details> <summary> <b> On the right hand side, what do the s_1, s_10, s_11... represent? </b> </summary>
<br> This represents the different sample IDs. This would be equivalent to the different people you sampled. Each person would have a unique sample ID, and every sample is assigned a different colour.

</details>

<details> <summary> <b> Looking at the plot itself, what do you notice about the groupings of the points? </b> </summary>
<br> 

Hopefully you should some notice **distinct groupings** of the points between the samples. 
$~$

**Looking at the plot**, we can see 4 distinct groupings, however the colours don't correlate with the groups,(ie. 1 group is a variety of colours instead of 1 single colour.) Applying what we leant about PPCA, we know that this means that the groupings are not influenced by sample_ID, but rather some other variable. We will look at other variables later.

<img width="600" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/49c88e51-73aa-4712-96f7-1cb60e89d063">

$~$


$~$


**Looking at the Y-axis**, we can see two distinct groupings; an upper group and a lower group (as highlighted by the yellow and pink boxes.) 

<img width="600" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/39ae7bfa-136e-4487-a8bb-285299b1aeda">

<details> <summary> What do you think this means in terms of similarity? </summary>
<br> The points in the upper group are more similar to each other than they are to the lower groups, and vice versa. The points in the lower groupings are more similar to each other than they the other (upper) group. 
</details>

$~$

**Looking at the X-axis** we can see 3 distinct groupings.

<img width="600" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/767fc7d1-75aa-404b-95b7-b1aa0f5ea86f">


We can apply the same logic to these groupings as well. The points in the left hand (dark blue) group are more similar to each other, as well as the points in the right hand (light blue) group are more similar to each other. In the middle group (green), we can also see two distinct groupings as part of this individual group, like we just looked at (upper and lower). Based on this alignment, the upper and lower groups inside the green groups are more similar to each other than they are to the other two groups (dark blue and light blue). 
</details>

<details> <summary> <b> What do you think the titles mean? </b> </summary>
<br> 
</details>

## Date

Now that we've look at the sample_ID, lets try another variable and see what effects that may have on it. Following the steps as we did [before](https://github.com/nikkinad/Tutorial/wiki/Understanding-the-Shiny-App#community-wide-ppca-test), change the plotting variable to **date**. You should produce a plot similar to this one: 

<img width="900" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/280e2e32-55e7-4ce7-bf05-70da68ed354f">

<details> <summary> <b> What do you think the colours mean? </b> </summary>
<br> 
</details>

<details> <summary> <b> What do you think this plot is telling us? </b> </summary>
<br> 
</details>

## Class

Again, lets try another variable and see how the plot might change. Following the exact same [steps](https://github.com/nikkinad/Tutorial/wiki/Understanding-the-Shiny-App#community-wide-ppca-test), change the plotting variable to **class**. You should produce a plot similar to this one: 

<img width="900" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/3bb7128c-cfee-4fb5-a994-31d9d79cd2c9">

class=colours 
explian what means

## O.W.L Grades
 
Again, lets try another variable and see how the plot might change. Following the exact same [steps](https://github.com/nikkinad/Tutorial/wiki/Understanding-the-Shiny-App#community-wide-ppca-test), change the plotting variable to **class**. You should produce a plot similar to this one: 
<img width="900" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/e8b32eb7-fe85-470f-b138-8449ecac7978">
## House
EFFECT SAVE 
Again, lets try another variable and see how the plot might change. Following the exact same [steps](https://github.com/nikkinad/Tutorial/wiki/Understanding-the-Shiny-App#community-wide-ppca-test), change the plotting variable to **class**. You should produce a plot similar to this one: 

<img width="900" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/a9e6eaad-cb1d-4749-bce7-0c1f57ca0dd2">
class=colours 
explian what means










