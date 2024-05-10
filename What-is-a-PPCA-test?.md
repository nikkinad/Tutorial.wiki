# What is PCA? 
Start by watching [this](https://www.youtube.com/watch?v=HMOI_lkzW08) video from StatQuest with Josh Starmer. He does a wonderful job explaining how PCA is a method that helps make sense of super messy data by considering different possibilities and uncertainties, giving clearer insights into patterns and relationships within the data.

## A deeper look

PCA or, **Principal Component Analysis (PCA)**, is currently the most used statistical technique for analyzing data. Poisson Principal Component Analysis (PPCA) is a method for explaining variance in a dataset affected by Poisson error, which is error that occurs when you measure counts of variables. It has a complicated name, but for our purposes, let's just focus on what it may mean. It might sound daunting, but there is no reason to be scared! 

## Let's break it down!

![image](https://github.com/nikkinad/Tutorial/assets/156600327/3a17fe40-59ee-4b6e-be9b-fb0059265cc0)

### Think of it like this: 

Imagine you ordered a bunch of different packages of animal stickers from Amazon. You want to explore what the difference is between each sticker pack. Do some packs have more stickers than others? Do some have more of one animal compared to an other? How are the sticker packs organized? Is it all amphibians in one, and all red animals in another? To answer your questions, you paste the stickers from each package in a different sticker book, and decide to figure out how to sort them, and classify them. 
<img width="500" alt="Screen Shot 2024-03-13 at 4 01 42 PM" src="https://github.com/nikkinad/Tutorial/assets/156600327/4e579b29-8361-40d4-963b-002e0c3a6a81">
<img width="500" alt="Screen Shot 2024-03-13 at 4 01 49 PM" src="https://github.com/nikkinad/Tutorial/assets/156600327/fe188e3b-abeb-4bab-87b1-e8de751719b8">

There's one big problem, animals have so many different qualities that are hard to apply to all. Birds and crabs can both be red, but they are still very different in terms of species. For example, birds may have feathers, a beak, and can fly; whereas crabs are decapods (ten legs), have shells, and move by crawling. This makes it really hard to sort your sticker books. One thing you do have is a count of each different animal sticker in each sticker book. (e.g., two pigs in the purple book, zero pigs in the green book, three elephants in the purple book, four elephants in the green book, etc), and a list of characteristics of each animal. 

If we were to compare the sticker books to the data set you've collected and analysed, the sticker books would represent the samples, or the sample sites. In your real data, you may have one sample from water, two samples from sand, and maybe another sample from mud. Each sample would be equivalent to one of the sticker packages that you pasted into the different sticker books (red/purple/yellow, etc...) The animal pictures would be equivalent to different species that may be present in each sample. There are so many different animal stickers in your sticker book, and they range from extremely different (like a spider vs. a whale) to very similar (like a frog vs. a toad), and it is exactly the same with the real data, many different types of species of [microorganisms]() in each sample, ranging from extremely different, to very similar. 

### Here's how it works:

**Data Collection**: First, you gather your data. In our example, this would be the pictures of the different animals. We then turn this large set of samples into a readable dataset. In the matrix for the animals, each row in the matrix represents one picture, and each column represents a different characteristic of the animal in the picture, like its size, color, or shape. 

**Principal Component Analysis (PCA)**: Now, PCA is like a magic tool that helps us simplify this matrix. It does this by finding patterns in the data and figuring out which characteristics are most important for describing the pictures. It looks at all the data points and tries to figure out the directions in which the data varies the most. Then, it reorganizes the data along these directions, called principal components, so that the most important information is captured in fewer dimensions. This process is often called "dimensionality reduction" because it flattens or compresses the data into a smaller number of dimensions while preserving as much of the original information as possible. However, it's important to note that PCA assumes the data is linear, and if it's not, there's a cost involved: the resulting plots might not accurately represent the underlying relationships. This means that if true relationships are not linear, PCA can distort the view of the data, potentially leading to misinterpretations or inaccuracies in analysis. So, instead of looking at all the intricate details of the data, PCA helps us focus on the most important aspects or features, making it easier to analyze and understand. 

Essentially, PCA helps us see the big picture by reducing the complexity of the data while keeping as much useful information as possible. For instance, it might find that one of the components (maybe the size of the animal) is really important, while another component (maybe the color) might not matter as much.

**Reduced Dimensionality**: The end result is a simplified version of our original data matrix. Instead of having tons of columns representing every little detail about the animals, we now have just a few columns that capture the most important information.

**Applications**: So, why do we do all of this? Well, it helps us in many ways! We can use PPCA to group similar pictures together, identify outliers (like a picture of a unicorn in a collection of real animals), or even generate new pictures that look like they belong with the ones we started with.

So, in essence, PCA is a clever mathematical tool that helps us make sense of large and complex sets of data, finding the most important patterns and simplifying things so we can understand them better.
PCA is a dimensionality reduction technique that seeks to find the main directions (**principal components**) in which the data varies the most.



Very basic (simple) summary of PPCA



We assume counts in samples comes from independent Poisson distributions which represent error in the number of species counted. First, PPCA estimates the means of each Poisson distribution because the mean is closer to the true number of species in each sample than the counts measured which might have errors. We use a log transformation of these estimated means instead of the raw counts to  reduce bias and correct for measurement error.

Second, PPCA performs PCA on the log transformed means to summarize the data using new characteristics constructed from the means. Since there might originally be a large number of species it is very useful to instead look at a small number of new characteristics (or principal components - PCs) of the data. These new PCs are constructed so that they represent the most variation in the data and allow you to predict the species as well as possible.