Welcome to the smiley-face wiki! :)

Project description:
A device that detects unregistered faces and sends alerts to personal emails.

Functionality:
1. Register faces when a button is pressed/through some other trigger.
2. Add people to send alerts to.
3. Create algorithm (what face recognition algorithm to use? dlib, create embedding, then calculate L2 and threshold it) to decide whether to send alerts.
4. Ask users whether they want to register the alerted face for a certain period.
5. Create a streaming client to upload photos when there is motion detected from the camera. 

Design decisions:
1. Threshold for sending alerts.
2. Whether the alerts should be sent real-time or as a daily summary.
3. The levels of alerts, how do you divide those?
4. Whether we want a UI for users to see detected faces.
5. Whether to store photos locally in the Pi and then upload to GCP instances or directly upload when a photo is taken. 

Useful links:
1. https://docs.python.org/2.7/library/email-examples.html
2. https://alvinalexander.com/linux-unix/how-use-scp-without-password-backups-copy

Presentation:
https://docs.google.com/presentation/d/11-omEki1shaXTJZQja4583kdRFqr8GYUz-bHmEn9HLo/edit?usp=sharing