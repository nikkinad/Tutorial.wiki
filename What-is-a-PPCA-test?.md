# What is PCA? 
Start by watching [this](https://www.youtube.com/watch?v=HMOI_lkzW08) video from StatQuest with Josh Starmer. He does a wonderful job explaining how PCA is a method that helps make sense of super messy data by considering different possibilities and uncertainties, giving clearer insights into patterns and relationships within the data.

# A deeper look

PCA or, **Principal Component Analysis (PCA)**, is currently the most used statistical technique for analyzing data. PCA is a dimensionality reduction technique that seeks to find the main directions (**principal components**) in which the data varies the most. Poisson Principal Component Analysis (PPCA) is almost the exact same, where it just explains variance in a dataset affected by Poisson error, which is error that occurs when you measure counts of variables, instead. It has a complicated name, but for our purposes, let's just focus on the basics of how it works. It might sound daunting, but there is no reason to be scared! 

# Let's break it down!

## Think of it like this: 
<p align="center">
 <img width="700" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/3a17fe40-59ee-4b6e-be9b-fb0059265cc0">
</p>


Imagine you ordered a bunch of different packages of animal stickers online. You want to explore what the difference is between each sticker pack. Do some packs have more stickers than others? Do some have more of one animal compared to an other? How are the sticker packs organized? Are there zoo animals in one pack, and a bunch of red animals in another? To answer your questions, you paste the all stickers from each package each in a different sticker book, and decide to figure out how to sort and classify them. 

<img width="1500" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/dedb127f-fa4d-452d-9549-b281e724bb15">

There's one big problem, animals have so many different qualities that are hard to apply to all. Birds and crabs can both be red, but they are still very different in terms of species. For example, birds may have feathers, a beak, and can fly; whereas crabs are decapods (ten legs), have shells, and move by crawling. This makes it really hard to sort your sticker books. One thing you do have is a count of each different animal sticker in each sticker book. (e.g., 2 pigs in the purple book, 0 pigs in the green book, 1 pig in the blue book, 1 alligator in the purple book, 0 alligators in the green book, 3 alligators in the blue book, etc), and a list of characteristics of each animal. 

If we were to compare the sticker books to the data set you've collected and analysed, the sticker books would represent the samples, or the sample sites. In your real data, you may have one sample from water, two samples from sand, and maybe another sample from mud. Each sample would be equivalent to one of the sticker packages that you pasted into the different sticker books (red/purple/yellow, etc...). The different species of animals would be equivalent to different species of [microorganisms](https://github.com/nikkinad/Tutorial/wiki/Microbiology-Basics) that may be present in each sample. There is a huge variety of different animal stickers in your sticker book, and they range from extremely different (like a spider vs. a whale) to very similar (like a frog vs. a toad), and it is exactly the same with the real data; many different types of species of microorganisms in each sample, ranging from extremely different to very similar. 

# Here's how it works:

## Data Collection:

First, we turn the data into a readable dataset, called a **matrix**. In the matrix, we'd have a list of all the samples and the characteristics. Each row in the matrix would represent one species, and each column would represent a different characteristic of the animal in the picture, like its size, color, or shape, and the sticker book it was in. For the real data set and analysis, it will be in [.csv](https://github.com/nikkinad/Tutorial/wiki/Background-about-csv-files-and-other-computational-terms) file format, but that can be tricky to read, so we'll look at in in table form. 
$~$

<img width="750" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/41bd99d8-7c2f-4419-9b83-ad0e86c7431c">

$~$

## Principal Component Analysis (PCA): 

Imagine our original dataset as a multidimensional space, where each dimension represents a different attribute of the data. For example, if we're analyzing the animal stickers, our dimensions could include **size, color, shape, etc.** Now, PCA is like a magic tool that helps us simplify this matrix, and helps us to understand which attributes matter the most. It does this by finding patterns in the data and figuring out which characteristics are **most important** for describing the stickers. It looks at all the data points and tries to figure out the directions in which the data varies the most. For instance, if you're analyzing the animal stickers and notice that size differences matter more than color variations, PCA will highlight this distinction. It achieves this by organizing the data into new dimensions, called **principal components**, that capture the most critical information while simplifying the overall structure. These principal components effectively capture the essence of our dataset in fewer dimensions. 

This process is often called **dimensionality reduction** because it flattens or compresses the huge, multidimensional dataset into a smaller number of dimensions, while trying to preserve as much of the original information as possible. 

However, it's important to note that PCA assumes the data is **linear**, and if it's not, there's a cost involved: the resulting plots might not accurately represent the underlying relationships. This means that if true relationships are not linear, PCA can distort the view of the data, potentially leading to misinterpretations or inaccuracies in analysis. So, instead of looking at all the intricate details of the data, PCA helps us focus on the most important aspects or features, making it easier to analyze and understand. 

Essentially, PCA helps us see the **big picture** by reducing the complexity of the data while keeping as much useful information as possible. For instance, like we guessed, PCA might find that one of the components (maybe the size of the animal) is really important, while another component (maybe the color) might not matter as much. With the animal stickers, we might be able to actually see the distinction and make guesses that we can confirm with PCA; but for microorganisms it can be much trickier. 
$~$

<img width="900" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/186408dd-c154-463f-b855-af866a44b798">

$~$
## Reduced Dimensionality: 
The end result is a **simplified version** of our original data matrix. We're essentially simplifying our data from multiple dimensions to just a few, while retaining the **most important** information. Instead of having tons of columns representing every little detail about the animals, we now have just a few that capture the most important information. Now, let's imagine plotting our simplified data on a graph with just **two axes**. These two axes represent the most **significant** variations in our data. For instance, if size and color are the most critical attributes of our animal stickers, one axis might represent size variation, while the other axis represents color variation.

In this simplified two-dimensional plot, **each** data point represents an observation (like an animal sticker), and its **position** on the plot reflects its characteristics along the two main dimensions identified by PCA. Data points that are **close** together on the plot share similar characteristics, while those **farther** apart are more dissimilar. 

By reducing our data to just two dimensions, we can visualize the relationships and patterns within the data much more easily. This graphical representation helps us understand how different observations relate to each other and identify any clusters or outliers present in the data. It's like looking at a map where each point represents a location, and their positions on the map reveal their spatial relationships.

$~$
<img width="900" alt="image" src="https://github.com/nikkinad/Tutorial/assets/156600327/344c3bdb-4aa5-4650-b6d4-1572ccd1db78">


$~$

## Applications: 
But **why** bother with PCA? Well, it helps us in many ways! 
Firstly, PCA makes it easier to see and understand big, complicated datasets. By simplifying the data, PCA lets us visualize it more clearly. This is super useful in fields like biology, where there are lots of different things to study, like different types of animals and their traits or habitats. 

Plus, PCA helps us find patterns in the data. It shows us the main ways the data varies, helping us spot similarities between things or find stuff that's different from the rest. We can use PPCA to group similar stickers together or even identify outliers (like a picture of a unicorn in a collection of real animals).

Also, PCA can make other fancy computer programs work better. By simplifying the data, it makes them run smoother and helps them do their job better.

So, in essence, PCA is a clever mathematical tool that helps us make sense of large and complex sets of data, finding the most important patterns and simplifying things so we can understand them better.

## [Return](https://github.com/nikkinad/Tutorial/wiki/Understanding-the-Shiny-App#community-wide-ppca-test) to start your own PPCA analysis now! 


