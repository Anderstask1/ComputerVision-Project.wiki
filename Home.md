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

## Driver attention evaluation
The driver attention evaluation is performed with the help of YOLO Object Detection and DLIB face detection. To run the algorithm, navigate to the project root and run the command

python driver_attention_evaluation.py --input <location_of_input_from_folder> --output <location_of_output_from_folder>

i.e. 'python driver_attention_evaluation.py --input videos/stereo_recording_1.0.mp4 --output output/stereo_recording_1.0.avi'

### YOLO Object Detection
To use YOLO on a video, navigate to the project root and run the command

python yolo_video.py --input <location_of_input_from_folder> --output <location_of_output_from_folder>

i.e. 'python yolo_video.py --input videos/car_chase_01.mp4 --output output/car_chase_01.avi'

### DLIB face detection
To use DLIB face detection, navigate to the project root and run the command

python facialMapping.py

The algorithm opens the webcam and perform face detection in real time.

### Repo structure
The structure of the repository is a tree layout with 4 folders:

- yolo-coco/ : The YOLOv3 object detector pre-trained (on the COCO dataset) model files. These were trained by the Darknet team.
- images/ : This folder contains static images for testing and evaluation purposes.
- videos/ : This directory contains the videos to be evaluated by the driver attention evaluation. The videos to be processed needs to be in MP4 format, so a conversion is needed if not so (see below).
- output/ : Output videos that have been processed by YOLO and annotated with bounding boxes and class names can go in this folder. The videos have also been processed by DLIB face detection and annotated with 68 points placed on detected face. 

## Convert .avi to .mp4

Convert AVI videos to MP4 format in VLC Media Player.

- In the VLC menu on top bar click Media > Convert/Save.
- In the Open Media window, click on Add to select videos you want to convert.
- Click on Convert/Save at the bottom
- In the Convert box, select the destination folder and the name for the new video file. Save the new video file as an .mp4 file.
- Under Profile, select MP4 video format from the list of formats. To obtain the best quality choose .H265 + MP3 (MP4).
- Click Start to convert.
- The converted video files are saved at your designated location.