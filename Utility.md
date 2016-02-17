TrackShower:  
Goal is to be able to separate the two types of topologies below (shower and track respectively):  

  [[ images/TrackShower/Electron.png ]]       [[ images/TrackShower/Muon.png ]]

To do this, exclude the "satellite" features (smaller, unmerged clusters) and focus on the body of the object. Various parameters of the contour and its (minimum) bounding box were examined for track-shower separation potential. Below are some failed parameter combinations(there are many other failed combinations of these params that are unlisted); showers are blue, tracks are red:

[[ images/TrackShower/BBHeight_div_BBWidth.png ]] [[ images/TrackShower/AreaCon_div_AreaBB.png ]] [[ images/TrackShower/Perim_v_Area.png ]]  

The approach taken by this algorithm is to store the max and min width of a contour along the length of the bounding box, as shown here:  
[[ images/TrackShower/Shower_vs_Track.jpg ]] 

The separation power of these MaxWidth / MinWidth is shown below:  
[[ images/TrackShower/MaxMinWidth.png ]]

For MaxWidth / MinWidth > 3, we snag 88% of shower sample and 18% of track sample.  We want to do better--potential future improvements include incorporating PCA analysis (e.g. branching).  

PCASegmentation