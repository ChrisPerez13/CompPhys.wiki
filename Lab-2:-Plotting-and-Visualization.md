# Goal
The goal of this lab was to learn how to plot complex functions and how to visualize them since we will be doing this throughout the semester. We downloaded data sets and modified them into arrays to be plotted showing their relationships. We downloaded images and 
created lines of best fit for a data set. Used standard deviation and mean lines on a histogram to show values.

# Overview
## Download Data Set 
Use the !wget to download data sets and use np.loadtxt to read the data
``` python
!wget
star_data = np.loadtxt('stars.txt')
```
## Plot Sine and Cosine Functions
```python
theta = np.linspace(0,2*np.pi,200)
r = np.sin(theta)
```
## Downloading Images
```python 
!wget
myimage = image.imread("_____")

plt.imshow(myimage)
```
## Fitting a Straight Line to Data
```python 
c = np.polyfit(x,y,1)
xline = np.linspace(xmin,xmax,100)
yline = np.polyval(c,xline)
```
## Histogram of Random Numbers Showing Mean and Standard Deviation
```python
gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

plt.axvline(np.mean(gauss_values),color='red')

plt.axvline(np.std(gauss_values),color='blue',linestyle='--')
plt.axvline(-np.std(gauss_values),color='cyan',linestyle='--')
```

# Important Figures
## Image of Star Data 
![image](https://github.com/ChrisPerez13/CompPhys/assets/92992501/4a1be86c-4dcd-484e-95cc-bd06d3b626d3)

## Image of Sin and Cos 
![image](https://github.com/ChrisPerez13/CompPhys/assets/92992501/d974be72-ca4e-4ba0-b8a1-883b90018a75)

## Custom Image 
![image](https://github.com/ChrisPerez13/CompPhys/assets/92992501/de524cd9-853b-435e-bf65-15f35196c4f9)

## Plot Showing Line of Best Fit
![image](https://github.com/ChrisPerez13/CompPhys/assets/92992501/0c18fa30-d923-43df-a75d-f0d0fbdf937f)


