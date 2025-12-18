# EclipseIR: Building OpenCV4 from Source 
## v4.12.0 On Linux (Kubuntu 25.04)
@251217aho

References:

* https://opencv.org/
* https://docs.opencv.org/4.12.0/index.html
* https://developer.ridgerun.com/wiki/index.php/Compiling_OpenCV_from_Source
* https://forum.opencv.org/t/build-opencv-4-9-0-from-source-on-ubuntu-with-build-opencv-java-on/18879

## Source

* https://github.com/erdTony/opencv/tree/4.x
* https://github.com/erdTony/opencv_contrib/tree/4.x Update fork

## Cleanup (per RidgeRun)

* $ `sudo apt purge libopencv-dev libopencv-python libopencv-samples libopencv*`

## Dependencies

* $ `sudo apt-get install build-essential`
* $ ``
* Python
  * Original: $ `sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev'
  * Revised:  $ `sudo apt-get install python-dev-is-python3 python-numpy libtbbmalloc2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev'
  * Result: 
    * E: Unable to locate package python-numpy
    * E: Unable to locate package libjasper-dev
    * E: Unable to locate package libdc1394-22-dev
  * Try RidgeRun: $ `sudo apt install build-essential cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libdc1394-22-dev python3-pip python3-numpy`
  * Result:
    * E: Package 'python-dev' has no installation candidate _(solved above)_
    * E: Unable to locate package python-numpy
    * E: Package 'libtbb2' has no installation candidate _(solved above)_
    * E: Unable to locate package libdc1394-22-dev
  * Needs: python-numpy libjasper-dev libdc1394-22-dev
  * NumPy:
    * Reference: https://numpy.org/install/
    * $ `udo snap install astral-uv --classic`












