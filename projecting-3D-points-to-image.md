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

Use following code to create axis.csv for viewing:

    (echo "-100,0,0,100,0,0,0";echo "0,-100,0,0,100,0,1";echo "0,0,-100,0,0,100,2") >axis.csv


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

To convert points from camera frame to image col,row and view use following command, with camera config sample above:

    cat projected.csv | image-pinhole to-pixels --config=config.json --fields=,,,,x,y,z >pixels.csv
    csv-to-svg header --width=1280 --height=960 --viewbox "0 0 1280 960" >pixels.svg
    cat pixels.csv | csv-to-svg point --fields=,,,,,,,x,y --colour=blue >>pixels.svg
    csv-to-svg footer >>pixels.svg

[[images/pixels.png]]
## Project points in world frame onto an image 
Using the cube.csv data created above, and assuming it to be in world frame, we want to first convert them to camera frame and then project them to image pixels

### Convert points from world frame to camera frame 
We use points-frame to map from world to camera in this example camera is at -10,-10,-10 in world frame with roll,pitch,yaw of 30,0,30 degrees. To convert the points and view:

    cat cube.csv | points-frame --fields=x,y,z --from="$(echo "10,10,10,-30,0,-30" | csv-units --from degrees --to radians --fields=,,,roll,pitch,yaw)" > points.csv
    echo "0,0,0,C" | view-points --fields=x,y,z,label --colour=yellow --weight=5 "points.csv;fields=x,y,z,label;colour=cyan;weight=5" "axis.csv;shape=line;fields=first,second,id"

[[images/tutorial-project-3d-points-to-image-points2.png]]

### Project the points onto the image plane 

Assume that the image is from a camera with focal distance 0.4. In camera frame, the focal point will have coordinates (0,0,0) and image plane could be defined by point (0,0,-0.4) and normal (0,0,1).

To project points onto image plane, run:

    cat "points.csv" | points-calc plane-intersection --fields=first --plane="0,0,-0.4,0,0,1" > projected.csv

to view projected points in world frame run these commands:

    cat "projected.csv" | points-frame --fields="x,y,z" --to="$(echo "10,10,10,-30,0,-30" | csv-units --from degrees --to radians --fields=,,,roll,pitch,yaw)"  \
        | points-frame --fields=",,,,x,y,z" --to="$(echo "10,10,10,-30,0,-30" | csv-units --from degrees --to radians --fields=,,,roll,pitch,yaw)" >"projected-world.csv"

    view-points "cube.csv;colour=white;weight=5;fields=x,y,z,label"\
        <( echo 0,0,0,F | points_to_world )";colour=green;weight=10;fields=x,y,z,label"\
        "projected-world.csv;colour=yellow;weight=5;fields=,,,label,x,y,z" \
        "projected-world.csv;shape=line;colour=yellow;fields=first,id,second"\
        "axis.csv;shape=line;fields=first,second,id"


[[images/tutorial-project-3d-points-to-image-projected2.png]]
To convert points from camera frame to image col,row and view use following command, with camera config sample above:

    cat projected.csv | image-pinhole to-pixels --config=config.json --fields=,,,,x,y,z >pixels.csv
    csv-to-svg header --width=1280 --height=960 --viewbox "0 0 1280 960" >pixels.svg
    cat pixels.csv | csv-to-svg point --fields=,,,,,,,x,y --colour=blue >>pixels.svg
    csv-to-svg footer >>pixels.svg

[[images/pixels2.png]]

## A real-life example

This example maps lidar 3D points to camera image and views them as overlay

### Translate from lidar to camera framework

    source $(which comma-application-util)
    comma_path_value_to_var --prefix=config < <(cat shrimp.json | name-value-convert --from=json --to=path-value) 
    cat velodyne.bin | points-frame --binary="t,5d,2ui,t" --fields=",x,y,z" --from="$config_velodyne_offset" --to="$config_ladybug_offset" --discard