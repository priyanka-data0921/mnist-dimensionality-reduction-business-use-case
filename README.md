# Exploring Dimensionality Reduction Techniques for Image Data

## Project Overview

This project explores how dimensionality reduction can make high-dimensional data easier to analyze and visualize. Using the MNIST handwritten-digit dataset, I compared four techniques—Principal Component Analysis (PCA), t-distributed Stochastic Neighbor Embedding (t-SNE), Locally Linear Embedding (LLE), and Multidimensional Scaling (MDS)—by reducing images from 784 pixel features to a two-dimensional representation.

The goal was not simply to run algorithms. It was to understand **why a business might reduce data dimensions, how different methods behave, and what trade-offs a product or business team should consider when selecting an approach.**

### Project Workflow

![Project workflow](<images/Dimensionality Reduction Project Workflow.png>)

## 1. Why Did We Do This?

Real-world datasets can contain hundreds or thousands of features. For image data, each pixel can be a feature. A large number of features can make data harder to explore, visualize, store, and process.

Dimensionality reduction transforms data into a smaller number of dimensions while attempting to retain useful information or structure.

For a business, this can help with:
- Exploring complex datasets and discovering patterns.
- Visualizing groups or similarities that are difficult to see in the original data.
- Reducing the number of input features before certain machine learning workflows.
- Managing trade-offs among processing time, information retention, interpretability, and model performance.

Dimensionality reduction is not automatically beneficial in every situation. The right method depends on the business objective, dataset, and downstream task.

## 2. Business Scenario

Imagine a company working with large volumes of product images, scanned documents, equipment photographs, or visual quality-inspection data. Each image may contain many pixel-level features.

A business or analytics team may want to explore whether images share visual patterns, identify groups for further investigation, or prepare data for a later machine learning workflow.

In this project, handwritten digit images provide a practical dataset for exploring that challenge. The experiment demonstrates dimensionality reduction and visualization; it does not build or validate a production image-recognition system.

## 3. Dataset and Approach

- **Dataset:** MNIST handwritten digits.
- **Input:** 5,000 images selected from the training portion of MNIST.
- **Original representation:** 28 × 28 grayscale pixels, or 784 features per image.
- **Target representation:** 2 dimensions, so the observations can be plotted on a 2D chart.
- **Labels:** Digit classes 0 through 9 were used to color the plots and visually inspect separation.

Each point in a visualization represents one image. Its color indicates the known digit label. The labels help us inspect the result; they are not used by these unsupervised dimensionality reduction methods to create the representation.

## 4. Algorithms Selected — What and Why?

### Principal Component Analysis (PCA)
PCA is a linear dimensionality reduction technique. It finds directions in the data that capture as much variance as possible. It is commonly used for exploratory analysis and as a preprocessing step.

**Why include it?** It provides a fast, widely used baseline and helps show what a linear projection can reveal.

### t-distributed Stochastic Neighbor Embedding (t-SNE)
t-SNE is a nonlinear technique designed primarily for visualizing high-dimensional data in a low-dimensional space. It aims to preserve local similarities, so nearby observations in the original space tend to remain nearby in the visualization.

**Why include it?** It is useful for exploring whether visually similar images form local groups.

### Locally Linear Embedding (LLE)
LLE is a nonlinear manifold-learning technique. It models how each observation relates to its nearby neighbors and attempts to preserve those local relationships in a lower-dimensional representation.

**Why include it?** It offers a different way to explore local structure compared with PCA and t-SNE.

### Multidimensional Scaling (MDS)
MDS creates a lower-dimensional representation that attempts to preserve pairwise distances between observations.

**Why include it?** It provides a distance-preservation perspective and allows comparison with the neighborhood-focused and variance-focused methods.

## 5. How Did We Do It?

1. Loaded the MNIST handwritten-digit dataset.
2. Used the first 5,000 training images for a consistent comparison.
3. Confirmed that each image had 784 pixel features.
4. Applied PCA, t-SNE, LLE, and MDS separately, reducing each image representation to two dimensions.
5. Measured the processing time for each method.
6. Plotted the two-dimensional results, using digit labels as colors.
7. Compared the visual patterns and processing times.

The same sample was used across the four methods so that the visualizations and timings could be compared on a consistent basis. Processing times are specific to this run and environment; they are not universal benchmarks.

## 6. Experimental Results

| Technique | Input dimensions | Output dimensions | Processing time |
|---|---:|---:|---:|
| PCA | 784 | 2 | 0.14 seconds |
| t-SNE | 784 | 2 | 19.05 seconds |
| LLE | 784 | 2 | 4.48 seconds |
| MDS | 784 | 2 | 68.80 seconds |

### Processing-Time Comparison

![Processing time comparison](<images/Processing Time by Dimensionality Reduction Method.png>)

### Visual observations

- **PCA:** Fastest in this experiment. The 2D plot showed substantial overlap among several digit classes.
- **t-SNE:** Produced the clearest visual separation of digit groups in this experiment, but took longer than PCA and LLE.
- **LLE:** Produced curved and elongated patterns, with noticeable overlap among several classes.
- **MDS:** Took the longest in this run and showed substantial overlap among many digit classes.

These are observations from this dataset, sample, parameter settings, and computing environment. Different settings or datasets can produce different outcomes.

## 7. What Are the Business Benefits?

The experiment illustrates several potential business benefits of dimensionality reduction:

- **Simpler exploration:** A 784-feature image can be represented on a 2D plot, making visual exploration easier.
- **Pattern discovery:** Teams can inspect whether observations appear to form groups or share similarities.
- **Method selection:** Comparing algorithms highlights that the fastest technique is not necessarily the one that produces the most visually separated groups.
- **More informed product decisions:** Product and analytics teams can discuss the objective first—visual exploration, preprocessing, or distance preservation—before choosing a technique.
- **Potential workflow efficiency:** Some dimensionality reduction methods can reduce input size for downstream models, although the effect on speed and accuracy must be tested for each model and dataset.

## 8. What Did We Learn?

1. Dimensionality reduction methods solve related but different problems.
2. PCA was the fastest method in this experiment, but its 2D visualization showed more overlap than t-SNE.
3. t-SNE produced clearer local groupings in this visualization, but required more processing time.
4. LLE and MDS offered alternative ways to represent the data, with different visual outcomes and computational costs.
5. No single algorithm is best for every business problem. Selection should be based on the intended use and validated with suitable evaluation criteria.

## 9. Limitations and Considerations

- A 2D visualization cannot preserve every detail of a 784-dimensional dataset.
- t-SNE is primarily a visualization tool. Distances between separate clusters, cluster sizes, and the gaps between groups should not be interpreted as exact global relationships.
- LLE and MDS results depend on algorithm settings and can require substantial computation.
- Processing times depend on hardware, software versions, sample size, and parameters.
- Visual separation alone does not prove that a representation will improve a predictive model. For a downstream prediction task, model performance should be measured on held-out data.
- The experiment used 5,000 images, not the complete MNIST dataset.

## 10. Product Manager Perspective

A Product Manager does not need to implement every dimensionality reduction algorithm from scratch, but should understand the decision behind using one.

Questions worth asking include:
- What business problem are we trying to solve: visualization, preprocessing, compression, or pattern discovery?
- How much information can we afford to lose?
- Does the reduced representation improve the downstream workflow or model?
- What are the processing-time and infrastructure trade-offs?
- Can business users interpret the output correctly?
- How will we validate that the approach creates measurable value?

The key lesson is to select a technique based on the business objective, not simply because an algorithm is available.

## 11. Tools and Technologies

- Python
- Jupyter Notebook
- scikit-learn
- Matplotlib
- MNIST dataset

## Conclusion

This project demonstrates a practical comparison of four dimensionality reduction techniques using handwritten image data. PCA offered the fastest 2D transformation in this experiment, while t-SNE produced the clearest visual grouping of the digit classes. LLE and MDS provided alternative representations with different computational and visual trade-offs.

The broader takeaway is that dimensionality reduction is a tool for making complex data more manageable and understandable. Choosing the right technique requires balancing the business objective, information preservation, interpretability, computational cost, and downstream performance.

---

*This is an educational portfolio project inspired by the study of dimensionality reduction and unsupervised learning. It is presented as a business-oriented exploration, not as a production-ready image-recognition solution.*


## Learning Approach and AI Assistance

ChatGPT was used as an AI learning assistant to help generate and explain parts of the Python code. The purpose of this project was not to claim that every line of code was written independently. The focus was to understand the business use case, why dimensionality reduction is useful, the purpose and trade-offs of the selected algorithms, and how to interpret the experimental results.

I bring functional experience in enterprise applications, CRM, business processes, and product workflows. I used this project to connect that experience with AI/ML concepts by reviewing and running the generated code, examining the outputs, and interpreting the results from a business and Product Manager perspective. The code is a learning aid; understanding the use case and the decisions behind the technology is the main learning objective.
