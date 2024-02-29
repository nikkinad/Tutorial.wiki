# What is PCA? 
Start by watching [this](https://www.youtube.com/watch?v=HMOI_lkzW08) video from StatQuest with Josh Starmer. He does a wonderful job explaining how PCA is a method that helps make sense of super messy data by considering different possibilities and uncertainties, giving clearer insights into patterns and relationships within the data.

## A deeper look

PCA or, **Principal Component Analysis (PCA)**, is currently the most used statistical technique for analyzing data. BUT, PCA is limited as it doesn't account for uncertainty in the data. **Probabilistic Principal Component Analysis (PPCA)** is like a more flexible version of PCA. It's used when we're dealing with data that might not be clear or perfect. PPCA is often preferred over traditional PCA, and is the technique we will be focusing on. 

## Let's break it down!

PPCA stands for Probabilistic Principal Component Analysis. It's a mathematical tool used to understand and simplify complex data. Think of it like this: imagine you have a huge collection of pictures of different animals, but you want to find a way to organize them neatly. This is similar to our data, the animals represent the huge number of different samples of the microbiome DNA we have. 

![image](https://github.com/nikkinad/Tutorial/assets/156600327/3a17fe40-59ee-4b6e-be9b-fb0059265cc0)

### Here's how it works:

**Data Collection**: First, you gather your data. In our example, this would be the pictures of the different animals. We then turn this large set of samples into a readable dataset. In the matrix for the animals, each row in the matrix represents one picture, and each column represents a different characteristic of the animal in the picture, like its size, color, or shape. 

**Principal Component Analysis (PCA)**: Now, PCA is like a magic tool that helps us simplify this matrix. It does this by finding patterns in the data and figuring out which characteristics are most important for describing the pictures. It looks at all the data points and tries to figure out the directions in which the data varies the most. Then, it reorganizes the data along these directions, called principal components, so that the most important information is captured in fewer dimensions. This process is often called "dimensionality reduction" because it flattens or compresses the data into a smaller number of dimensions while preserving as much of the original information as possible. However, it's important to note that PCA assumes the data is linear, and if it's not, there's a cost involved: the resulting plots might not accurately represent the underlying relationships. This means that if true relationships are not linear, PCA can distort the view of the data, potentially leading to misinterpretations or inaccuracies in analysis. So, instead of looking at all the intricate details of the data, PCA helps us focus on the most important aspects or features, making it easier to analyze and understand. 

Essentially, PCA helps us see the big picture by reducing the complexity of the data while retaining as much useful information as possible. For instance, it might find that one of the componants, the size of the animal, is really important, while another componant, the color, might not matter as much.

**Reduced Dimensionality**: The end result is a simplified version of our original data matrix. Instead of having tons of columns representing every little detail about the animals, we now have just a few columns that capture the most important information.

**Applications**: So, why do we do all of this? Well, it helps us in many ways! We can use PPCA to group similar pictures together, identify outliers (like a picture of a unicorn in a collection of real animals), or even generate new pictures that look like they belong with the ones we started with.

So, in essence, PCA is a clever mathematical tool that helps us make sense of large and complex sets of data, finding the most important patterns and simplifying things so we can understand them better.
PCA is a dimensionality reduction technique that seeks to find the main directions (**principal components**) in which the data varies the most.