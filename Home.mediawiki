== snark library: motivation ==
We slowly release into '''snark''' library parts of the large code base created over years in [http://www.acfr.usyd.edu.au/ ACFR], Australian Centre for Field Robotics at Sydney University. '''snark''' contains the stuff that may be missing in other robotics and math libraries like opencv, Eigen, PCL, etc: algorithms, tools, sensor and actuator adaptors, etc.

=== why snark⸮ ===
* '''[http://en.wikipedia.org/wiki/The_Hunting_of_the_Snark snark]''' is an unseen creature that can move on the land and in the water - that's what we work on in [http://www.acfr.usyd.edu.au ACFR], too
* like '''[http://github.com/acfr/comma comma]''' used as a name for our other library, '''[http://en.wikipedia.org/wiki/Irony_punctuation snark]''' is a punctuation mark: '''⸮'''

== library overview ==
See the doxygen documentation for more: [http://acfr.github.com/snark]
* '''actuators''': actuator adaptors
** '''quickset''': quickset pantilt control
* '''[[graphics]]''': classes and utilities for editing and viewing 3d data, both realtime streaming and offline; requires '''qt4''' and '''qt3d'''
* '''[[imaging]]''': classes and utilities for realtime and offline image processing; requires '''opencv''', '''tbb'''
* '''math''': generic utilities and algorithms
* '''[[point_cloud]]''': 3d point cloud algorithms; requires '''eigen3'''
* '''sensors''': adaptors for lidars, cameras, etc
** '''dc1394''': firewire camera adaptor and streaming application; requires '''libdc1394''', '''opencv''', '''tbb'''
** '''gige''': prosilica gige camera adaptor and streaming application; requires proprietary prosilica '''libAVI''', '''opencv''', '''tbb'''
** '''sick''': ldmrs sick lidar adaptors and streaming application; requires '''eigen3'''
** '''velodyne''': velodyne lidar adaptors and streaming application; requires '''eigen3''', '''pcap'''
* '''tbb''': wrappers for intel tbb
* '''timing''': time utilities
* '''visiting''': visiting traits (for more info on visiting see [https://github.com/acfr/comma/wiki/visiting])

== applications overview ==
* '''[[actuators|quickset-pantilt-control]]''': control quickset pantilt
* '''[[actuators|quickset-pantilt-from-console]]''': convert console key presses to pantilt control commands
* '''[[graphics|view-points]]''': view multiple point cloud streams in realtime and offline
* '''[[graphics|label-points]]''': manually label multiple point clouds
* '''[[imaging|cv-cat]]''': transform, filter, and view cv::Mat-style images on the fly
* '''[[imaging|image-accumulate]]''': accumulate cv::Mat-style images from the streams of numbers
* '''[[math points-frame]]''': transform a stream of 3d points into a different coordinate frame (e.g. georeferencing)
* '''[[math math-deg2rad]]''': convert degrees to radians
* '''[[math math-rad2deg]]''': convert radians to degrees
* '''[[math math-rotation-convert]]''': convert between roll-pitch-yaw and quaternions
* '''[[point-cloud|points-to-voxels]]''': take a stream of points, output voxel indices and centroids
* '''[[point-cloud|points-to-voxel-indices]]''': take a stream of points, decorate with voxel indices
* '''[[sensors|fire-cat]]''': stream image data from a firewire camera
* '''[[sensors|gige-cat]]''': stream image data from a prosilica gige camera
* '''[[sensors|sick-ldmrs-stream]]''': configure and stream lidar data from sick ldmrs lidar
* '''[[sensors|sick-ldmrs-to-csv]]''': convert a stream sick ldmrs lidar data to 3d points in csv format
* '''[[sensors|velodyne-to-csv]]''': convert velodyne data stream to 3d points in csv format
* '''[[sensors|velodyne-thin]]''': thin down and compress velodyne data on the fly

== downloads ==
=== release 1.0 ===
If building from source:
 git clone https://github.com/acfr/snark.git -b v1.0

==== Linux ====
Currently, you need to build release from source (see below)

==== Windows ====
Installer: [http://acfr.github.com/snark/1.0/windows/snark-1.0.0-win32.exe]

== installation from source ==
=== Linux ===
Currently, only building from source.

Requires boost, at least 1.42; [http://github.com/acfr/comma]; and cmake. See specific libraries above for more dependencies.

Something like:
 mkdir ~/src
 cd ~/src
 git clone https://github.com/acfr/snark.git
 mkdir -p ~/build/snark
 cd ~/build/snark
 ccmake ~/src/snark
 make
 sudo make install
=== Windows ===
Use cmake and visual studio (VS9 and later should work) as usual...
<font color=red>todo</font>: write a better doc