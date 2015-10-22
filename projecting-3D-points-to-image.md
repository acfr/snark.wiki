This tutorial shows how to project 3D points from camera frame to image pixels.


### Sample data
To create sample data points representing a cube run following command:

    cat <<eof > cube.csv
    -1,-1,5,0
    -1,1,5,1
    1,-1,5,2
    1,1,5,3
    -1,-1,7,4
    -1,1,7,5
    1,-1,7,6
    1,1,7,7
    eof

view dataset:

    view-points "cube.csv;fields=x,y,z,label;colour=white;weight=5"

[[images/tutorial-project-3d-points-to-image-cube.png]]

## Project points in camera frame onto an image
Suppose we want to project the cube onto an image.

### Project the points of the cube onto the image plane

Assume that the image is from a camera with focal distance 2. In camera frame, the focal point will have coordinates (0,0,0) and image plane could be defined by point (0,0,-2) and normal (0,0,1).

To project points onto image plane, run:

    cat cube.csv | points-calc plane-intersection --fields=first --plane=0,0,-2,0,0,1 > projected.csv
    view-points "cube.csv;colour=white;weight=5;fields=x,y,z,label"\
        <( echo 0,0,0,F )";colour=green;weight=10;fields=x,y,z,label"\
        "projected.csv;colour=yellow;weight=5;fields=,,,label,x,y,z" \
        "projected.csv;shape=line;colour=yellow;fields=first,id,second"

[[images/tutorial-project-3d-points-to-image-projected.png]]
### Convert the points on the image plane to pixel 
Here is a sample config for camera:

    cat <<EOF >config.json
    {
        "sensor_size":
        {
            "x": "1.28",
            "y": "0.96"
        },
        "image_size":
        {
            "x": "1280",
            "y": "960"
        },
        "focal_length": "1604.556762695312",
        "principal_point":
        {
            "x": "645.4481811523438",
            "y": "469.3671875"
        },
        "distortion":
        {
            "radial":
            {
                "k1": "0",
                "k2": "0",
                "k3": "0"
            },
            "tangential":
            {
                "p1": "0",
                "p2": "0"
            },
            "map": ""
        }
    }
    EOF

To convert points from camera frame to image col,row and view use following command:

    cat projected.csv | image-pinhole to-pixels --config=config.json --fields=,,,,x,y,z >pixels.csv
    csv-to-svg header --width=1280 --height=960 --viewbox "0 0 1280 960" >pixels.svg
    cat pixels.csv | csv-to-svg point --fields=,,,,,,,x,y --colour=blue >>pixels.svg
    csv-to-svg footer >>pixels.svg

[[images/pixels.png]]
## Project points in world frame onto an image 

### Convert points from world frame to camera frame 

todo: use points-frame

### Project the points of the cube onto the image plane 

todo

### Convert the points on the image plane to pixel 

todo

## Distort image 

todo?



Then, 

To calculate rays connecting the points to a focus point at 2,0,0 and then project on a plane at 4,0,0 and perpendicular to x axis, we use points-calc plane-intersection as below:

    cat cube.csv | csv-paste - value=2,0,0 line-number | points-calc plane-intersection --fields first,second --plane 4,0,0,1,0,0 > intersections.csv

To view the rays and their projection use following command:

    view-points "intersections.csv;fields=x,y,z,,,,label;weight=3;colour=yellow" "intersections.csv;shape=line;colour=yellow" "intersections.csv;shape=line;colour=red;fields=,,,first,,second" "intersections.csv;colour=red;fields=,,,,,,label,x,y,z" <(echo 2,0,0,focus)";fields=x,y,z,label;colour=green;weight=10"

[[images/Screenshot from 2015-10-21 12:05:36.png]]