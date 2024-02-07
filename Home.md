Welcome to the Computer-Vision-with-Camera wiki!
# Yolo5 is used for live detection of objects through Laptop camera

     import cv2
     import torch
     from yolov5 import YOLOv5  # Import the YOLOv5 model

     # Load the pre-trained YOLOv5 model
     model = torch.hub.load('ultralytics/yolov5', 'yolov5s', pretrained=True)  # Adjust 'yolov5s' as needed for different sizes

     # Connect to the computer's webcam
     cap = cv2.VideoCapture(0)  # 0 corresponds to the default camera, you can change it if you have multiple cameras

<img width="1015" alt="Screen Shot 2024-02-07 at 11 06 47 AM" src="https://github.com/mousavibehnam85/Computer-Vision-with-Camera/assets/154640858/e2a0e75f-2bab-4a94-858b-ff6333b64ac2">


     while True:
         # Capture frame-by-frame
         ret, frame = cap.read()

         # Perform inference
         results = model(frame)  # Use the model directly with parentheses instead of .predict()

         # Process results
         detections = results.xyxy[0]  # Detections in xyxy format

          # Iterate through detections and draw boxes
         for det in detections:
              x1, y1, x2, y2, conf, cls = det.cpu().numpy()
              class_name = results.names[int(cls)]

              # Draw rectangle
              cv2.rectangle(frame, (int(x1), int(y1)), (int(x2), int(y2)), (255, 0, 0), 2)

              # Put label
              cv2.putText(frame, f'{class_name} {conf:.2f}', (int(x1), int(y1-10)), cv2.FONT_HERSHEY_SIMPLEX, 0.5, (255, 255, 255), 2)

          # Display the resulting frame
          cv2.imshow("Webcam Detections", frame)

          # Break the loop if 'q' is pressed
          if cv2.waitKey(1) & 0xFF == ord('q'):
              break 
      # Release the webcam and close all OpenCV windows
      cap.release()
<img width="1680" alt="Screen Shot 2024-01-31 at 6 13 23 PM" src="https://github.com/mousavibehnam85/Computer-Vision-with-Camera/assets/154640858/95d1ff0c-7ccc-4530-853d-17b2b7db1826">

      cv2.destroyAllWindows()        

