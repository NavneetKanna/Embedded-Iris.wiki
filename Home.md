Welcome to the Embedded-Iris wiki!

Vaishnav Raj Moorkoth (2815238M) 
Shawn (2640985M)
Navneet Kanna (2805480V)
Sisin (2836836S)

# Embedded Iris
Welcome to the Embedded-Iris wiki!

# OCR Function

The OCR function is called when the button for the interrupt is pushed by the user, a picture taken by the camera and processing is done to analyze the text in it. The text is played back to the user via passing it through the text to speech synthesizer. Currently the function is able to read out labels, further optimizations are required to read out the ingredients and allergens of the item.
![OCR_flowchart](https://user-images.githubusercontent.com/123562792/232617304-25f7c690-61ab-47a1-b607-495e374e2927.png)


# Obstacle Detection Function

Obstacle detection is one of the major functions of the Embedded Iris. Using an ultrasonic sensor ultrasonic rays are continuously emitted and received using the emitter-receiver, by calculating the ray's travel time the distance between the obstacle and the user is calculated. The user will be warned about the obstacle. 
![obstacle detection_page-0001](https://user-images.githubusercontent.com/125972234/232618933-347d1b3e-616b-4a05-a64d-0a33d6e4858b.jpg)


# Object Detection Function
We are using the YOLOv5 Model trained on the coco dataset to detect objects. First we load the net. Then we do a forward pass with the image captured which outputs 25,200 detections. Then we iterate through each of them and choose only the good ones based on a threshold. Next we perform minMaxLoc and acquire index of best class score. If class score is above a threshold it means that it is a good detection and perform NMS on them. Then we get the corresponding class names.
![OD_Flowchart](https://github.com/NavneetKanna/Embedded-Iris/blob/main/Images/od_flowchart.png?raw=true)


# Circuit Diagram

![circuit diagram](https://user-images.githubusercontent.com/125972234/232619197-55a42294-c763-4abb-b74f-f10986a5e3b8.jpg)


# Overview of the flowchart

![Embedded Iris](https://user-images.githubusercontent.com/123562792/232620022-bc8cf761-726a-43e0-92f4-daac513a2664.png)

