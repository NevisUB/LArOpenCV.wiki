Clustering in OpenCV is based on objects called "contours"

SBCluster

TCluster:  
Poor naming choice -- "T" stands for "Threshold". First, this algorithm down samples an image (number of bins in x and y are user settable). Then, it applies OpenCV blur and thresholding:  

[[ images/TCluster_Blur_Thresh.png ]]  

Finally, it does contour finding:  
[[ images/TCluster.png ]]