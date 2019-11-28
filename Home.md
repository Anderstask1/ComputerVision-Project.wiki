# Wiki

## Anaconda virtual environment
Activate on Dell XPS 15 with the command:

conda activate comp-vision-project


## ZED sdk

### Applications
To run ZED sdk applications, navigate to '/usr/local/zed/tools' and run

./ZED\<name_of_application>

i.e. './ZED\ Depth\ Viewer'

### Record
To record a video with the ZED stereo camera and sdk, run the 'ZED Explorer' application and hit the record button. The file is saved to '/home/anderstask1/Documents/ZED/'

### Export
To export stereo video recording from .svo file to .avi or a series of images, navigate to '/usr/local/zed/sample/svo\ recording/export/build/' and run 

./ZED_SVO_Export

This command demands three input parameters: path of file, path to save the converted file and 0/1/2/3 to determine the mode. Example:

./ZED_SVO_Export "/home/anderstask1/Documents/ZED/HD720_SN15490_13-56-02.svo" "/home/anderstask1/Documents/ZED/HD720_SN15490_13-56-02.avi" 0


P.S. the export possibility is made possible by creating a 'build' folder in '/usr/local/zed/sample/svo recording/export/' and executing the cmake file with the 'make' command.

## YOLO Object Detection
To use YOLO on a video, navigate to '/home/anderstask1/Documents/Kyb/ComputerVision/ComputerVision-Project/yolo-object-detection' and run the command

python yolo_video.py --input <location_of_input_from_folder> --output <location_of_output_from_folder>

i.e. 'python yolo_video.py --input videos/car_chase_01.mp4 --output output/car_chase_01.avi'