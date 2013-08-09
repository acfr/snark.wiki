# Building snark with opencv

## Windows
1. download the pre-built windows package: [http://opencv.org/downloads.html]
2. run the installer to extract to somewhere/opencv
3. in cmake for snark, delete any previous references to opencv, hit configure
4. set OpenCV_DIR = somewhere/opencv/build
5. hit configure and everything should be set automatically