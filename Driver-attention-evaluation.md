The driver attention evaluation is performed with the help of YOLO Object Detection and DLIB face detection. To run the algorithm, navigate to the project root and run the command

python driver_attention_evaluation.py --input <location_of_input_from_folder> --output <location_of_output_from_folder>

i.e. 'python driver_attention_evaluation.py --input videos/stereo_recording_1.0.mp4 --output output/stereo_recording_1.0.avi'

# YOLO Object Detection
To use YOLO on a video, navigate to the project root and run the command

python yolo_video.py --input <location_of_input_from_folder> --output <location_of_output_from_folder>

i.e. 'python yolo_video.py --input videos/car_chase_01.mp4 --output output/car_chase_01.avi'

# DLIB face detection
To use DLIB face detection, navigate to the project root and run the command

python facialMapping.py

The algorithm opens the webcam and perform face detection in real time.

# Repo structure
The structure of the repository is a tree layout with 4 folders:

- yolo-coco/ : The YOLOv3 object detector pre-trained (on the COCO dataset) model files. These were trained by the Darknet team.
- images/ : This folder contains static images for testing and evaluation purposes.
- videos/ : This directory contains the videos to be evaluated by the driver attention evaluation. The videos to be processed needs to be in MP4 format, so a conversion is needed if not so (see below).
- output/ : Output videos that have been processed by YOLO and annotated with bounding boxes and class names can go in this folder. The videos have also been processed by DLIB face detection and annotated with 68 points placed on detected face.