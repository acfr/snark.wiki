This tutorial shows how to project 3D points from camera frame to image pixels.

To create sample data points representing a cube run following command:

    cat <<eof > cube.csv
    -1,-1,10
    -1,1,10
    1,-1,10
    1,1,10
    -1,-1,12
    -1,1,12
    1,-1,12
    1,1,12
    eof

Suppose we want to project the cube onto an image.

* Project points in camera frame onto an image *

** Project the points of the cube onto the image plane **

Assume that the image is from a camera with focal distance 2.

Then, 

To calculate rays connecting the points to a focus point at 2,0,0 and then project on a plane at 4,0,0 and perpendicular to x axis, we use points-calc plane-intersection as below:

    cat cube.csv | csv-paste - value=2,0,0 line-number | points-calc plane-intersection --fields first,second --plane 4,0,0,1,0,0 > intersections.csv

To view the rays and their projection use following command:

    view-points "intersections.csv;fields=x,y,z,,,,label;weight=3;colour=yellow" "intersections.csv;shape=line;colour=yellow" "intersections.csv;shape=line;colour=red;fields=,,,first,,second" "intersections.csv;colour=red;fields=,,,,,,label,x,y,z" <(echo 2,0,0,focus)";fields=x,y,z,label;colour=green;weight=10"

[[images/Screenshot from 2015-10-21 12:05:36.png]]

