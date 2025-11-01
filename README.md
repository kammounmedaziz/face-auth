# Face Authentication System

A ready-to-integrate face authentication module for any Python project. This system allows users to register their faces and authenticate via face recognition.

## Features

- Face registration: Capture and store face encodings for users.
- Face login: Authenticate users by comparing live face captures to stored encodings.
- Preprocessing utilities: Image preprocessing for better recognition accuracy.
- Easy integration: Import the `face_auth` module into your project.

## Quick Setup (PowerShell on Windows)

1. Create a virtual environment and activate it:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

## Usage

### Register a User

```python
from face_auth.register import register_user

# Register a user with their name
register_user("John Doe")
```

This will capture images from the webcam, process them, and store the face encoding.

### Authenticate a User

```python
from face_auth.login import authenticate_user

# Authenticate a user
user_name = authenticate_user()
if user_name:
    print(f"Welcome, {user_name}!")
else:
    print("Authentication failed.")
```

### Preprocessing

```python
from face_auth.utils.preprocess import preprocess_image

# Preprocess an image for better recognition
processed_img = preprocess_image(image)
```

## Integration into Your Project

1. Copy the `face_auth` folder into your project.
2. Install the required dependencies (`pip install -r requirements.txt`).
3. Import and use the modules as shown above.

The system uses OpenCV for camera access and face_recognition for face detection and encoding. Ensure your environment has a webcam for registration and login.

## Notes

- Requires a webcam for face capture.
- Face encodings are stored in a local file (`face_encodings.pkl`). Ensure proper security for production use.
- For production, consider adding encryption for stored encodings and secure storage options.
