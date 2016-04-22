# Clustering
Clustering in OpenCV is based on objects called "contours". Given a collection of pixels, the standard contour finding algorithm relies on gradients in 8-bit single channel images, possibly assisted by an edge detector such as Canny, to define boundaries. Contours are a useful tool for 

* shape analysis... _what does it look like_.
* object detection... _where is it_.
* possible recognition... _what is it_.

## SBCluster
Dilate, blur, then threshold the image converting to a binary image, run contour finding
[[images/sbcluster.png]]

## TCluster:  
Poor naming choice -- "T" stands for "Threshold". This algorithm takes a down-sampled image (number of x,y bins are user settable) from LArDownImage. Then, it applies OpenCV blur and thresholding:  

[[ images/TCluster_Blur_Thresh.png ]]  

Finally, it does contour finding:  
[[ images/TCluster.png ]]