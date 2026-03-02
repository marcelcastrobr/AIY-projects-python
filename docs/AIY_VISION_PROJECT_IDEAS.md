# AIY Vision Kit Project Ideas

A curated collection of project ideas for the [Google AIY Vision Kit](https://aiyprojects.withgoogle.com/vision/), organized by category. Each project includes a difficulty rating, description, and relevant resources.

**Difficulty Levels:**
- **Beginner** - Minimal coding, uses pre-built models
- **Intermediate** - Some Python experience, minor model customization
- **Advanced** - ML knowledge, custom model training or complex integrations

---

## Table of Contents

1. [Nature & Wildlife](#nature--wildlife)
2. [Robotics & Vehicles](#robotics--vehicles)
3. [Accessibility & Assistive Tech](#accessibility--assistive-tech)
4. [Home Automation & Smart Home](#home-automation--smart-home)
5. [Art & Creative](#art--creative)
6. [Education & Learning](#education--learning)
7. [Security & Surveillance](#security--surveillance)
8. [Unique & Experimental](#unique--experimental)

---

## Nature & Wildlife

### 1. Bird Species Identifier
**Difficulty:** Intermediate

Identify bird species visiting your garden feeder using the Vision Kit camera. Log sightings with timestamps and build a local bird census over time.

- Train or fine-tune an image classifier on bird species datasets
- Use a motion-triggered capture to save battery
- Log results to a CSV or cloud dashboard

**Resources:**
- [Cornell Lab Bird Dataset](https://www.birds.cornell.edu/home/)
- [TensorFlow Image Classification](https://www.tensorflow.org/tutorials/images/classification)

---

### 2. Pollinator Monitor
**Difficulty:** Intermediate

Monitor flowers in your garden and count/classify visiting pollinators (bees, butterflies, hoverflies). Track pollinator activity over days and seasons.

- Position camera near flowering plants
- Use object detection to identify and count insects
- Log data with weather/time correlations

**Resources:**
- [iNaturalist Datasets](https://www.inaturalist.org/)

---

### 3. Wildlife Trail Camera
**Difficulty:** Beginner

Deploy the Vision Kit as a trail camera that detects and photographs animals using the built-in object detection model. Solar-powered for remote locations.

- Use the built-in MobileNet model for animal detection
- Trigger photo capture only when an animal is detected
- Store images on SD card with timestamps

**Resources:**
- [AIY Vision Kit Object Detection](https://aiyprojects.withgoogle.com/vision/#makers-guide)

---

### 4. Plant Health Monitor
**Difficulty:** Advanced

Analyze plant leaves for signs of disease, nutrient deficiency, or pest damage. Provide early warnings to gardeners.

- Train a classifier on plant disease datasets (PlantVillage)
- Capture periodic images of plant leaves
- Send alerts via email or push notification when issues are detected

**Resources:**
- [PlantVillage Dataset](https://plantvillage.psu.edu/)
- [Plant Disease Detection with Deep Learning](https://arxiv.org/abs/1604.03169)

---

### 5. Cloud Type Classifier
**Difficulty:** Intermediate

Point the camera at the sky and classify cloud types (cumulus, stratus, cirrus, etc.). Build a local weather prediction log based on cloud patterns.

- Train on cloud image datasets
- Correlate cloud types with subsequent weather conditions
- Display predictions on a small attached screen

---

## Robotics & Vehicles

### 6. Autonomous Line-Following Robot
**Difficulty:** Intermediate

Build a small robot that follows a line on the floor using the Vision Kit for visual processing instead of traditional IR sensors.

- Mount Vision Kit on a wheeled chassis (e.g., Pi-compatible robot kit)
- Use color detection to identify and follow a colored line
- PID control for smooth navigation

**Resources:**
- [Raspberry Pi Robot Kits](https://www.raspberrypi.com/products/)

---

### 7. Gesture-Controlled RC Car
**Difficulty:** Intermediate

Control a remote-controlled car using hand gestures detected by the Vision Kit camera.

- Use the built-in face/hand detection or train a custom gesture model
- Map gestures to motor commands (forward, backward, turn)
- Wireless communication via Bluetooth or Wi-Fi

---

### 8. Obstacle-Avoiding Robot
**Difficulty:** Advanced

Create a robot that navigates a room autonomously by detecting obstacles with the Vision Kit camera and planning routes around them.

- Combine object detection with simple path planning
- Use depth estimation or object size for distance approximation
- Add ultrasonic sensors for close-range backup detection

---

### 9. Visual Maze Solver
**Difficulty:** Advanced

Build a robot that visually interprets a physical maze from above (or navigates inside one) and solves it using computer vision.

- Overhead camera captures maze layout
- Image processing to extract maze structure
- Pathfinding algorithm (A*, BFS) to compute solution
- Robot executes the computed path

---

### 10. Drone Landing Pad Detector
**Difficulty:** Advanced

Train the Vision Kit to recognize a specific landing pad pattern, enabling precision autonomous drone landing.

- Custom-trained model for pad detection
- Output coordinates for landing guidance
- Communicate with drone flight controller via serial/Wi-Fi

---

## Accessibility & Assistive Tech

### 11. Sign Language Interpreter
**Difficulty:** Advanced

Recognize basic sign language gestures and convert them to text or speech, helping communication with hearing-impaired individuals.

- Train a model on ASL hand sign datasets
- Real-time classification with text-to-speech output
- Start with the alphabet, expand to common phrases

**Resources:**
- [ASL Alphabet Dataset (Kaggle)](https://www.kaggle.com/datasets/grassknoted/asl-alphabet)

---

### 12. Object Narrator for the Visually Impaired
**Difficulty:** Beginner

Use the built-in object detection model to identify objects in the camera view and speak their names aloud, assisting visually impaired users.

- Leverage pre-built MobileNet object detection
- Text-to-speech output via speaker
- Wearable form factor (clip-on or lanyard)

**Resources:**
- [AIY Vision Kit Joy Detector Demo](https://aiyprojects.withgoogle.com/vision/#makers-guide--run-a-joy-detector)

---

### 13. Facial Expression Reader
**Difficulty:** Intermediate

Detect facial expressions (happy, sad, angry, surprised) and vocalize them for visually impaired users to understand emotional context in conversations.

- Use the built-in face detection + joy detection as a starting point
- Extend with a custom expression classifier
- Audio feedback for each detected emotion

---

### 14. Text Reader (OCR Assistant)
**Difficulty:** Intermediate

Point the camera at printed text (books, signs, labels) and have the device read it aloud using OCR and text-to-speech.

- Use Tesseract OCR or Google Cloud Vision API
- Process frames in real-time or on button press
- Speak results via connected speaker

**Resources:**
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract)

---

### 15. Medication Label Reader
**Difficulty:** Intermediate

Help elderly or visually impaired users identify medications by reading pill bottle labels and speaking the medication name and dosage.

- OCR on prescription labels
- Match against a personal medication database
- Voice output with dosage reminders

---

## Home Automation & Smart Home

### 16. Smart Doorbell with Face Recognition
**Difficulty:** Intermediate

Recognize family members and known visitors at the door. Announce who is at the door or send an alert for unknown visitors.

- Train a face recognition model on household members
- Integrate with a speaker for announcements
- Send phone notifications with a snapshot for unknowns

**Resources:**
- [Face Recognition Python Library](https://github.com/ageitgey/face_recognition)

---

### 17. Pet Monitor & Feeder
**Difficulty:** Intermediate

Detect when your pet is near the food bowl and log feeding times. Optionally trigger an automatic feeder or alert you if the pet hasn't eaten.

- Object detection to identify pet near bowl area
- Log activity with timestamps
- Trigger servo-based feeder or send notification

---

### 18. Package Delivery Detector
**Difficulty:** Beginner

Detect when a delivery person drops off a package at your door and send an instant notification with a photo.

- Use person detection (built-in model) + motion in a defined zone
- Capture photo and send via email, Telegram, or push notification
- Log all delivery events

---

### 19. Laundry Cycle Monitor
**Difficulty:** Intermediate

Point the camera at your washing machine display and detect when a cycle has finished using visual change detection.

- Monitor a specific region of interest for display changes
- Simple image differencing or digit OCR on the timer
- Send notification when cycle completes

---

### 20. Garage Occupancy Detector
**Difficulty:** Beginner

Detect whether a car is present in the garage and report status to a home automation system (Home Assistant, MQTT).

- Object detection for vehicle presence
- Publish status to MQTT broker
- Integrate with Home Assistant for automations

**Resources:**
- [Home Assistant MQTT Integration](https://www.home-assistant.io/integrations/mqtt/)

---

## Art & Creative

### 21. AI Photo Booth
**Difficulty:** Beginner

Create a fun photo booth that detects faces, overlays fun effects (hats, glasses, mustaches), and prints or emails the result.

- Face detection with the built-in model
- OpenCV overlays for effects
- Trigger capture with a physical button
- Optional: thermal printer for instant prints

---

### 22. Emotion-Reactive Light Display
**Difficulty:** Intermediate

Detect facial expressions and control an LED strip or smart lights to change colors based on the detected mood.

- Joy detection (built-in) or custom emotion classifier
- Map emotions to colors (happy=yellow, sad=blue, etc.)
- Control NeoPixel strips or Philips Hue lights

**Resources:**
- [NeoPixel on Raspberry Pi](https://learn.adafruit.com/neopixels-on-raspberry-pi)

---

### 23. Style Transfer Portrait Studio
**Difficulty:** Advanced

Capture a photo and apply neural style transfer to render it in the style of famous paintings (Van Gogh, Monet, Picasso).

- Capture image with Vision Kit
- Run style transfer model (TensorFlow or PyTorch)
- Display result on screen or send to phone

**Resources:**
- [TensorFlow Style Transfer](https://www.tensorflow.org/tutorials/generative/style_transfer)

---

### 24. Time-Lapse with Event Detection
**Difficulty:** Beginner

Capture time-lapse footage but intelligently speed up or slow down based on detected activity (people, movement, objects).

- Standard time-lapse capture
- Use object detection to tag "interesting" frames
- Post-process to create a variable-speed time-lapse

---

### 25. Drawing/Sketch Classifier
**Difficulty:** Intermediate

Point the camera at hand-drawn sketches and have the system guess what was drawn, similar to Google's Quick Draw game.

- Train on the Quick Draw dataset
- Real-time classification of drawings
- Fun game mode with scoring

**Resources:**
- [Quick Draw Dataset](https://quickdraw.withgoogle.com/data)

---

## Education & Learning

### 26. Math Problem Solver
**Difficulty:** Advanced

Point the camera at a handwritten math equation, recognize it via OCR, and display the solution.

- Handwriting OCR for mathematical symbols
- Parse the equation and solve using SymPy or similar
- Display solution on screen or speak it

**Resources:**
- [SymPy - Symbolic Mathematics](https://www.sympy.org/)

---

### 27. Insect/Bug Identifier for Kids
**Difficulty:** Intermediate

A kid-friendly device that identifies insects and displays fun facts about them. Great for outdoor education and nature walks.

- Train classifier on common insect species
- Display species name, fun facts, and safety info
- Kid-friendly UI with colorful output

---

### 28. Constellation Identifier
**Difficulty:** Advanced

Point the camera at the night sky and identify visible constellations, overlaying names and mythology information.

- Star detection and pattern matching
- GPS + time for sky map alignment
- Overlay constellation outlines on a display

---

### 29. Recycling Sorter Assistant
**Difficulty:** Intermediate

Identify objects and tell the user which bin they belong in (recycle, compost, landfill). Great for teaching kids about waste sorting.

- Train classifier on common household waste items
- Voice output: "This goes in recycling!"
- Track and display household recycling stats

---

### 30. Flash Card Quiz Game
**Difficulty:** Beginner

Show physical flash cards to the camera. The system reads the card (OCR) and quizzes the student on the answer, providing audio feedback.

- OCR to read card content
- Match to Q&A database
- Score tracking and encouragement via audio

---

## Security & Surveillance

### 31. Intruder Alert System
**Difficulty:** Beginner

Detect people in restricted areas (backyard at night, office after hours) and send immediate photo alerts to your phone.

- Person detection using built-in model
- Time-based rules (only alert after 10 PM)
- Photo capture + push notification via Telegram/email

---

### 32. License Plate Logger
**Difficulty:** Advanced

Detect and read license plates of vehicles entering your driveway. Log plates with timestamps and flag unknown vehicles.

- ALPR (Automatic License Plate Recognition) pipeline
- OCR on detected plate regions
- Maintain whitelist of known plates
- Alert on unknown plates

**Resources:**
- [OpenALPR](https://github.com/openalpr/openalpr)

---

### 33. Crowd Density Estimator
**Difficulty:** Advanced

Estimate the number of people in a scene and trigger alerts when a space becomes too crowded (useful for event management or room capacity monitoring).

- Person detection + counting
- Set capacity thresholds
- Real-time dashboard or alerts

---

### 34. Unusual Activity Detector
**Difficulty:** Advanced

Learn the "normal" patterns of activity in a scene and flag unusual events (someone loitering, an object left behind, activity at unusual hours).

- Background modeling and anomaly detection
- Train on normal activity patterns for the specific scene
- Alert with snapshot when anomaly is detected

---

## Unique & Experimental

### 35. Dog Breed Identifier
**Difficulty:** Intermediate

Identify dog breeds from camera images. Great for a fun "what breed is that dog?" gadget during walks or at dog parks.

- Fine-tune a classifier on the Stanford Dogs Dataset
- Display breed name, characteristics, and fun facts
- Works as a portable handheld device

**Resources:**
- [Stanford Dogs Dataset](http://vision.stanford.edu/aditya86/ImageNetDogs/)

---

### 36. Fashion Style Advisor
**Difficulty:** Advanced

Analyze clothing items and suggest outfit combinations, color matching, or style tips based on detected garments and colors.

- Clothing detection and color analysis
- Rule-based or ML-based style recommendations
- Voice or screen output

---

### 37. ASL Finger Spelling Tutor
**Difficulty:** Intermediate

Help people learn ASL finger spelling by providing real-time feedback on their hand signs compared to the correct form.

- Custom hand gesture classifier for ASL alphabet
- Show target letter, user attempts, system provides feedback
- Progress tracking and practice modes

---

### 38. Posture Checker
**Difficulty:** Intermediate

Monitor your sitting posture at a desk and alert you when you're slouching. Uses person/pose detection to estimate body position.

- Detect head/shoulder positions relative to baseline "good posture"
- Gentle audio or LED reminder when slouching detected
- Track posture quality over time

---

### 39. Food Calorie Estimator
**Difficulty:** Advanced

Photograph a plate of food, identify the items, and provide a rough calorie estimate based on detected food types and portion sizes.

- Food item classification (train on food datasets)
- Portion size estimation from image
- Nutritional database lookup

**Resources:**
- [Food-101 Dataset](https://data.vision.ee.ethz.ch/cvl/datasets_extra/food-101/)

---

### 40. Emotion-Driven Music Player
**Difficulty:** Intermediate

Detect the user's facial expression and automatically play music that matches or improves their mood.

- Face detection + emotion classification
- Map emotions to Spotify playlists or local music folders
- Happy face = upbeat music, sad face = cheerful music to uplift

---

### 41. Rock-Paper-Scissors Robot
**Difficulty:** Intermediate

Play rock-paper-scissors against the Vision Kit! The camera recognizes your hand gesture and the system makes its own play.

- Train hand gesture classifier for rock, paper, scissors
- Add a small display or LEDs to show the computer's choice
- Track win/loss statistics

---

### 42. Parking Spot Finder
**Difficulty:** Advanced

Mount the camera overlooking a parking lot and detect available spots. Display availability on a dashboard or screen.

- Vehicle detection in defined parking zones
- Real-time occupancy map
- Web dashboard or display showing available spots

---

## Getting Started

### Prerequisites
- [Google AIY Vision Kit](https://aiyprojects.withgoogle.com/vision/) assembled and working
- Raspberry Pi Zero W (included in kit) with Raspbian
- AIY Vision Kit SD image flashed and booted
- Basic Python knowledge

### Quick Tips
1. **Start with the built-in demos** - The kit comes with face detection, object detection, and joy detection. Run these first to verify everything works.
2. **Use the AIY Python library** - The `aiy.vision` module provides convenient wrappers for the Vision Bonnet.
3. **Start simple, iterate** - Begin with a Beginner project and build confidence before tackling Advanced ones.
4. **Leverage transfer learning** - For custom classifiers, use transfer learning on MobileNet rather than training from scratch.
5. **Join the community** - The [AIY Projects community](https://www.hackster.io/google/products/vision-kit) on Hackster.io has many shared builds and ideas.

### Useful Links
- [AIY Projects Official Site](https://aiyprojects.withgoogle.com/)
- [AIY Vision Kit Maker's Guide](https://aiyprojects.withgoogle.com/vision/#makers-guide)
- [AIY Projects GitHub](https://github.com/google/aiyprojects-raspbian)
- [TensorFlow Lite for Microcontrollers](https://www.tensorflow.org/lite/microcontrollers)
- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)
- [Hackster.io AIY Projects](https://www.hackster.io/google/products/vision-kit)

---

*This document is a living collection of ideas. Contributions and new project suggestions are welcome!*
