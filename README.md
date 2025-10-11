# Machine Learning

![](https://media.licdn.com/dms/image/D5612AQFQdYob-XRpkA/article-cover_image-shrink_720_1280/0/1710750874997?e=2147483647&v=beta&t=j9Ldybg7aZVUnpu4GuhFGYrtuP9hA-LRgMuqIsmt1bc)

## 0. Setting UP (Assuming exiting conda environment)

`conda create -n jupyter_nbext python=3.10 -y`

`conda activate jupyter_nbext`

`pip install -r requirements.txt`

-  install the nbextensions static files (classic notebook)
`jupyter contrib nbextension install --user`
`jupyter-nbextension install rise --py --sys-prefix`
`jupyter-nbextension enable rise --py --sys-prefix`


-optionally enable a given nbextension (example)
`jupyter nbextension enable codefolding/main`


## 1. Introduction to Machine Learning

- To read this course, run in folder where the notebook is located:
  
  `jupyter nbconvert 1.\ Introduction\ to\ Machine\ Learning.ipynb --to slides --no-input --post serve`

- Lab1: Data Preprocessing for Regression
- Lab2: Data Preprocessing for Classification

## 2. Supervised Learning: Linear Models

- Lab3: Solving a Regression Task 
- Lab4: Solving a Classification Task

## 3. Supervised Learning: Kernelization

- Lab5: Kernel Methods 
- 
## 4. Supervised Learning: Model Slection and Ensemble Learning

- Lab6: Model Selection   
- Lab7: ensemble Learning 

## 5. Unsupervised Learning: Dimension Reduction and Clustering

- Lab8: Unsupervised Learning 

## 6. Introduction to Neural Networks

- Lab9: MNIST data analysis 
- Lab10: CIFAR10 data analysis 
- Lab11: Sentiment Analysis 
- 
## Final Project

- Free to choose
- Default: Bank Customer's churning rate prediction and customers profiling