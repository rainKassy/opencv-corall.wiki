Coral Dev Board: Real-Time Inference with OpenCV + Edge TPU
1. Overview
This project demonstrates real-time video inference using the Coral Dev Board, a USB camera, and a model
accelerated by the Edge TPU. It uses OpenCV to handle video stream and overlay detection results.
You will:
- Capture frames from a USB camera
- Run object detection on each frame using a TFLite model optimized for Edge TPU
- Display live annotated video with object labels and FPS
2. File Structure and Requirements
Required files:
- model.tflite - a TFLite model compiled for Edge TPU.
- labels.txt - label definitions, one per line.
- coral_live_inference.py - the main Python script.
Dependencies:
- OpenCV: pip3 install --user opencv-python
- PyCoral: sudo apt install python3-pycoral
- Model & labels: download from Google Coral:
- Model: https://dl.google.com/coral/canned_models/mobilenet_ssd_v2_coco_quant_postprocess_edgetpu.tflite
- Labels: https://dl.google.com/coral/canned_models/coco_labels.txt
3. Step-by-Step Code Breakdown
- Import libraries (OpenCV, PyCoral, numpy)
- Load labels from labels.txt
- Initialize Edge TPU interpreter with make_interpreter
- Open camera with cv2.VideoCapture
- Read frames, resize and convert to RGB
- Run inference with interpreter.invoke()
- Get detection boxes and scale them to original image size
- Overlay rectangles and labels on the frame
- Show FPS counter
- Display video with cv2.imshow(), exit on 'q'
- Cleanup resources
4. Execution Flow (Logic Diagram)
[Camera Capture] -> [Resize + RGB] -> [TPU Inference] -> [Bounding Box Extraction] -> [Scale to Frame Size] -> [Draw
Coral Dev Board: Real-Time Inference with OpenCV + Edge TPU
Box + Label + FPS] -> [Show with cv2.imshow()]
5. Common Errors and Fixes
- Camera not found -> Use ls /dev/video*, try other indexes like 1 or 2.
- 'pycoral not found' -> Install: sudo apt install python3-pycoral
- Mmap error on model -> Model file is corrupt or wrong. Redownload.
- Labels format error -> Use label file with '0 background', '1 person', ...
- Imshow not working -> Use SSH with -X or -Y (X11 forwarding)
6. Optimizing FPS
- Reduce model size (use smaller TFLite models)
- Use grayscale input if model supports
- Avoid too large resolution from camera
- Profile: disable drawing temporarily to measure raw inference time
7. Expanding the Project
- Save video with cv2.VideoWriter
- Forward results to flight controller via UART using pyserial
- Use GPIO to trigger actions based on detections
- Add MQTT or REST API to send events to other systems (e.g. Home Assistant)
- Implement telemetry overlay or object tracking
8. Porting to Other Boards
- Raspberry Pi: can run same code, slower inference (unless with Coral USB)
- Jetson Nano: replace PyCoral with TensorRT or OpenCV DNN
- PC/Linux: run as is with CPU-only inference using normal TFLite mode