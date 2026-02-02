Lighting Sensitivity Image Classifier

Problem:
I wanted to see how changes in lighting affect the accuracy of an image classification model. This matters because AI models often fail in real-world conditions that are different from their training data.

Solution
I used Google Teachable Machine to train an image classifier with two classes using a webcam. I then tested the model in different lighting conditions and retrained it with darker images to improve performance.

Tools:
Google Teachable Machine
Webcam
Image classification model

Results:
Before changing the lighting, the model had about 90–100% accuracy. When tested in a darker room, accuracy dropped to around 65–70%, but after retraining with dark-lighting images, accuracy improved back to about 90–100% with fewer wrong predictions.

Learning:
I learned that AI models are very sensitive to changes in lighting and need diverse training data to work reliably in real-world conditions.
