This tutorial shows how to project 3D points from camera frame to image pixels.

To create sample data representing a cube run following command:

    cat <<eof > cube.csv
    -1,-1,-1
    -1,-1,1
    -1,1,-1
    -1,1,1
    1,-1,-1
    1,-1,1
    1,1,-1
    1,1,1
    eof