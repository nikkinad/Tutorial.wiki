### What is PPCA? 
Start by watching [this](https://www.youtube.com/watch?v=HMOI_lkzW08) video from StatQuest with Josh Starmer.  

PCA or, ***Principal Component Analysis (PCA)***, is currently the most used statistical technique for analyzing data. BUT, PCA is limited by the fact that it is not based on a statistical model.

***Probabilistic Principal Component Analysis (PPCA)*** introduces a flexible approach to jointly model metabolomic data and additional covariate information.

Probabilistic principal component analysis (PPCA) is often preferred over traditional principal component analysis (PCA) when dealing with uncertain or noisy data. 

PCA is a dimensionality reduction technique that seeks to find the directions (**principal components**) in which the data varies the most. However, PCA assumes that the data is deterministic and noise-free, which may not always be the case in real-world scenarios. 

Principal Component Analysis (PCA) is a method used to simplify complex data by reducing its dimensions, (by finding patterns and relationships between different variables). It looks at all the data points and tries to figure out the directions in which the data varies the most. Then, it reorganizes the data along these directions, called principal components, so that the most important information is captured in fewer dimensions. This process is often called "dimensionality reduction" because it flattens or compresses the data into a smaller number of dimensions while preserving as much of the original information as possible. So, instead of looking at all the intricate details of the data, PCA helps us focus on the most important aspects or features, making it easier to analyze and understand. Essentially, PCA helps us see the big picture by reducing the complexity of the data while retaining as much useful information as possible.

Assumes that the data is linear, and if it is not there comes with a cost, the plots might not end up right. 

PPCA, on the other hand, extends PCA by introducing a probabilistic framework, allowing it to handle uncertainty and noise in the data more effectively. 

By modeling the data as a *probabilistic distribution*, PPCA can provide more robust and reliable results, especially when dealing with incomplete or corrupted datasets, (which our data set is most likely.) PPCA can also provide probabilistic interpretations of the principal components, giving insights into the uncertainty associated with each component. PPCA is like regular PCA but with a built-in way to deal with situations where things aren't perfectly clear, making it more useful in real-world scenarios where data can be messy or uncertain, and is a powerful tool for in situations where the underlying data may be uncertain or noisy.


`If true relationships are not linear, distort the view`