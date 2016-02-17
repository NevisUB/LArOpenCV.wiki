Clustering in OpenCV is based on objects called "contours"

SBCluster

TCluster:  
Poor naming choice -- "T" stands for "Threshold". This algorithm takes a down-sampled image (number of x,y bins are user settable) from LArDownImage. Then, it applies OpenCV blur and thresholding:  

[[ images/TCluster_Blur_Thresh.png ]]  

Finally, it does contour finding:  
[[ images/TCluster.png ]]