# Computer Vision & Audio Detection Tasks

A single web app (`ai_computer_vision_tasks_suite.html`) containing six machine learning, computer vision, and audio detection tasks, along with the project report and the original Age & Gender Detector project.

## Tasks Included

1. **Car Colour Detection** — Detects cars and people in traffic images. Draws a red box for blue cars and a blue box for other cars, and shows the total count.
2. **Sign Language Detection** — Recognizes hand signs from images and live webcam video. Active only between 6:00 PM and 10:00 PM.
3. **Nationality Detection** — Predicts nationality and emotion from an image with specific outputs based on nationality (Indian: age, emotion, dress colour; US: age, emotion; African: emotion, dress colour; Other: nationality, emotion).
4. **Long Hair Identification** — For ages 20–30, assigns gender based on hair length (long hair as Female, short hair as Male). Outside that range, predicts actual gender.
5. **Age & Emotion Detection (Voice)** — Processes male voices only (rejects female voices). If age is over 60, marks as Senior Citizen and detects emotion; under 60, shows age only.
6. **Senior Citizen Identification** — Detects multiple people in a video or webcam feed, marks anyone over 60 as a Senior Citizen, and saves age, gender, and visit time to `store_visits.csv`.

## Files in This Repository

- `ai_computer_vision_tasks_suite.html` — Main web application for all 6 tasks
- `AI & Computer Vision Tasks Suite - Project Report.pdf` — Detailed project report
- `gender detector final project.zip` — Original Age & Gender Detector project

## How to Run

1. Download or clone this repository.
2. Open `ai_computer_vision_tasks_suite.html` in Chrome or Edge.
3. Pick any tab to test it with an image, audio clip, or webcam.
