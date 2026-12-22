# AI_FOR_STEM

**A five-in-one artificial intelligence and machine learning trainer for STEM education.**

AI_FOR_STEM brings five AI learning modules into one graphical application. Students can collect data, train models, compare results and test their own AI systems. The platform supports hands-on learning without requiring students to write code for routine experiments.

## Project objectives

- Make AI and machine learning easier to understand through practical activities.
- Provide a common platform for image, object, pose, audio and tabular data experiments.
- Help students understand data collection, training, validation, testing and prediction.
- Support classroom demonstrations, science projects and STEM research.

## Five AI modules

| Module | Method | Example activity | Potential application |
|---|---|---|---|
| Image AI | Histogram of Oriented Gradients (HOG) and machine learning | Classify images of bottles, phones and rulers | Waste segregation and product quality inspection |
| Object AI | YOLO object detection | Detect multiple objects in a camera frame | Inventory counting and object localisation |
| Pose AI | YOLO body keypoints and machine learning | Recognise hands-up and hands-on-waist poses | Exercise feedback and gesture-controlled interfaces |
| Audio AI | Mel-frequency cepstral coefficients (MFCCs) and machine learning | Recognise claps, whistles and background sounds | Musical instrument recognition and machine sound monitoring |
| Data AI | Supervised classification and regression | Predict a target from a spreadsheet | Sensor monitoring, motion classification and numerical prediction |

These practical applications are examples of possible uses. They are not claims of validated industrial deployment.

## Key features

- Graphical desktop launcher with five colour-coded AI modules.
- Local browser launcher for module selection and camera management.
- Webcam scanning, camera selection and live preview.
- Personalised datasets using images, body poses, audio clips and spreadsheets.
- Image annotation and custom YOLO detector training.
- Comparison of machine learning models and performance graphs.
- Real-time prediction in the camera and audio modules.
- Export of trained models, results and graphs, where supported.
- Spreadsheet-based classification and regression with batch prediction.

## System requirements

- Windows 10 or 11 PC (the supplied batch scripts target Windows).
- 64-bit Python 3.11 recommended by the installation script.
- Python and pip available from the command line.
- Webcam for Image AI, Object AI and Pose AI.
- Microphone for Audio AI.
- Internet access to install dependencies and download pretrained YOLO weights when needed.
- Sufficient storage and memory for the selected datasets and training tasks.

An NVIDIA GPU is optional. YOLO training may be slower on a CPU. Other Python versions and operating systems require compatibility checks.

## Installation

Download the repository using GitHub's **Code → Download ZIP** option, then extract it. Alternatively, clone the repository using the clone URL shown on GitHub.

Open the folder containing the five numbered batch files. These may be inside the `ALL_IN_ONE_AI/` folder if the original ZIP structure is retained.

### Option 1: Windows batch files

Run the following files in order:

| File | Purpose |
|---|---|
| `01_INSTALL_REQUIREMENTS.bat` | Install the required Python libraries |
| `02_VERIFY_ALL_IN_ONE_AI.bat` | Verify installed packages and trainer files |
| `03_RUN_PYTHON_GUI.bat` | Start the Python desktop launcher |
| `04_RUN_HTML_GUI.bat` | Start the local browser launcher |
| `05_TEST_CAMERA_MAPPING.bat` | Check camera indices and camera preview |

The first two steps are intended for initial setup. If verification reports **ACTION REQUIRED**, resolve the listed errors before starting a trainer.

### Option 2: Manual installation

Open Command Prompt or a terminal in the application folder.

```bash
python --version
python -m pip install --upgrade pip setuptools wheel
python -m pip install -r requirements_all_in_one_ai.txt
python -m pip check
python verify_all_in_one_ai.py
```

Start the desktop launcher:

```bash
python all_in_one_ai_5in1_launcher.py
```

Or start the local browser launcher:

```bash
python web_launcher/app.py
```

Open the following address in a web browser:

```text
http://127.0.0.1:8765
```

Keep the server terminal open. Press Ctrl+C to stop it.

**Important:** The browser interface is a local launcher and camera manager. It opens the five Python desktop applications. It does not run model training entirely inside the browser.

## Camera setup

1. Open either launcher.
2. Scan camera indices 0–9.
3. Select the required webcam and click **Use Camera**.
4. Preview the camera to confirm the correct device.
5. Close the desktop preview or click **Stop Preview** in the browser.
6. In the browser launcher, select **Verify Modules** and confirm all five are found.
7. Open Image AI, Object AI or Pose AI.

The selected camera index is passed to the vision trainers. The included camera consistency update uses a shared DirectShow backend by default on Windows. This prevents silent switching to another camera backend if the selected camera is busy.

If a camera fails, close other applications using it. Then run `05_TEST_CAMERA_MAPPING.bat` and check the selected index.

## How to conduct an AI experiment

1. Select a suitable AI module.
2. Define the categories or prediction target.
3. Collect and label representative data.
4. Prepare separate training and evaluation data.
5. Train the selected model or compare several models.
6. Review the results and identify incorrect predictions.
7. Test the trained model using new, unseen samples.
8. Save the model, graphs and results as required.

### Module-specific workflows

**Image AI:** Import labelled image folders or collect webcam images. Extract HOG features, compare classifiers and test the best model on new images.

**Object AI:** Import or capture images. Draw bounding boxes, assign object labels, prepare the YOLO dataset and train a detector. Load the trained weights for real-time detection.

**Pose AI:** Create named pose classes and record examples. Extract body keypoints and joint-angle features. Train classifiers and recognise poses using a webcam.

**Audio AI:** Select a microphone and record labelled sound clips. Extract audio features, compare classifiers and test live sounds.

**Data AI:** Import a CSV, TSV, TXT, XLSX or XLS file. Inspect columns, choose a target and select classification or regression. Configure training, validation and testing splits. Compare four or five models, review graphs and predict new data files.

## Machine learning methods

The classification trainers offer models such as:

- Random Forest
- Decision Tree
- Support Vector Machine (SVM)
- K-Nearest Neighbours (KNN)
- Logistic Regression
- Neural Network

Data AI also supports regression using Random Forest, Decision Tree, Support Vector Regression, KNN Regressor, Ridge Regression and Neural Network.

Object AI uses Ultralytics YOLO. Pose AI uses pretrained YOLO pose estimation for feature extraction.

## Performance evaluation

Available evaluation tools vary by module and selected task. They include:

- Accuracy, precision, recall and F1-score.
- Confusion matrices, ROC curves and precision–recall curves.
- Model comparison and feature-space visualisation.
- YOLO detection metrics and training plots.
- Regression evaluation, residual plots and feature importance.
- Learning curves and data inspection in Data AI.

High accuracy on one dataset does not guarantee reliable performance in other settings. Test models with independent samples under varied conditions.

## Saved model formats

| Module | Format |
|---|---|
| Image AI | `.joblib` |
| Object AI | `.pt` (YOLO weights) |
| Pose AI | `.joblib` classifier and YOLO pose weights |
| Audio AI | `.joblib` |
| Data AI | `.joblib` preprocessing and estimator pipeline |

Load model files only from trusted sources.

## Main dependencies

- CustomTkinter and Tkinter
- NumPy, SciPy and pandas
- OpenCV and Pillow
- scikit-learn, Matplotlib and joblib
- Ultralytics, PyTorch and PyYAML
- sounddevice
- openpyxl and xlrd
- Flask

The complete direct dependency list is in `requirements_all_in_one_ai.txt`. PyTorch is installed through Ultralytics.

## Repository structure

The following files are inside the application folder:

```text
ALL_IN_ONE_AI/
├── 01_INSTALL_REQUIREMENTS.bat
├── 02_VERIFY_ALL_IN_ONE_AI.bat
├── 03_RUN_PYTHON_GUI.bat
├── 04_RUN_HTML_GUI.bat
├── 05_TEST_CAMERA_MAPPING.bat
├── all_in_one_ai_5in1_launcher.py
├── personalized_image_ai_trainer_gui_v3_manual_hog.py
├── personalized_multi_object_ai_trainer_gui_v3.py
├── personalized_yolo_pose_classifier_gui.py
├── personalized_audio_classifier_gui.py
├── all_in_one_ai_data_trainer_gui.py
├── camera_utils.py
├── verify_all_in_one_ai.py
├── TEST_CAMERA_MAPPING.py
├── requirements_all_in_one_ai.txt
├── START_HERE.txt
├── STUDENT_QUICK_START.md
├── CAMERA_CONSISTENCY_FIX_v1_5.txt
├── WINDOWS_PERMISSION_FIX_v1_4.txt
└── web_launcher/
    ├── app.py
    └── templates/
        └── index.html
```

The package also includes earlier documentation and a file manifest. This README uses the new repository name, while existing application filenames retain the original ALL-IN-ONE-AI name.

## Troubleshooting

| Issue | Suggested action |
|---|---|
| Python is not recognised | Install Python and enable the PATH option. |
| Missing library | Run the requirements installer and verification script again. |
| Webcam opens incorrectly | Run the camera mapping test and select the correct index. |
| Webcam is busy | Stop all previews and close other camera applications. |
| Microphone input is unavailable | Check system permissions and select the correct input device. |
| YOLO weights are missing | Allow the official pretrained weights to download or provide a valid checkpoint. |
| Object AI reports a file access error | Use a writable local project folder outside cloud-synchronised directories. |
| Training is slow | Use smaller datasets or reduce YOLO training settings. |
| Browser launcher does not open | Keep the Flask server running and open the localhost address manually. |

## Educational and responsible use

- Collect balanced, well-labelled data.
- Obtain consent before recording people, voices or identifiable images.
- Do not upload private datasets, recordings or participant details to a public repository.
- Use unseen test samples and report errors honestly.
- Use the platform for learning and experimentation, not safety-critical decisions.

## Licence

No licence file is included in the supplied package. Check the repository owner's terms and the licences of third-party libraries and pretrained models before redistribution or commercial use.
