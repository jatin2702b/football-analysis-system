# Football Match Analysis System ⚽

## Overview

Football Match Analysis System is a computer vision and machine learning project that analyzes football match videos to track players, the ball, and key match events. The system uses object detection, tracking, team classification, camera movement estimation, and speed-distance calculations to generate meaningful insights from match footage.

## Features

* Player Detection and Tracking
* Ball Detection and Tracking
* Team Assignment Based on Jersey Colors
* Camera Movement Estimation
* View Transformation
* Player Speed Estimation
* Distance Covered Calculation
* Ball Possession Analysis
* Annotated Video Generation

## Project Structure

```text
football-analysis-system/
│
├── camera_movement_estimator/
├── player_ball_assigner/
├── speed_and_distance_estimator/
├── team_assigner/
├── trackers/
├── utils/
├── view_transformer/
├── training/
├── models/
├── input_videos/
├── output_videos/
├── stubs/
├── main.py
└── yolo_inference.py
```

## Technologies Used

* Python
* OpenCV
* YOLO
* NumPy
* Pandas
* Scikit-Learn
* Jupyter Notebook

## Workflow

1. Load football match video.
2. Detect players and ball using YOLO.
3. Track detected objects across frames.
4. Assign players to teams based on jersey colors.
5. Estimate camera movement.
6. Transform field coordinates.
7. Calculate player speed and distance covered.
8. Generate annotated output video with analytics.

## Installation

Clone the repository:

```bash
git clone https://github.com/jatin2702b/football-analysis-system.git
cd football-analysis-system
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Place the input video inside the `input_videos` folder and run:

```bash
python main.py
```

The processed video and analysis results will be generated in the `output_videos` directory.

## Results

The system can:

* Track players and the ball throughout the match
* Identify team affiliations
* Estimate player movement statistics
* Measure speed and distance covered
* Produce an annotated match analysis video

## Future Improvements

* Real-time match analysis
* Player identification and recognition
* Tactical heatmaps
* Pass network visualization
* Expected Goals (xG) analysis
* Advanced match statistics dashboard

## Author

Jatin Bisht

GitHub: https://github.com/jatin2702b
