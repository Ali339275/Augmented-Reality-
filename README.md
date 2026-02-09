# Augmented Reality with OpenCV

## Overview

This project explores **augmented reality (AR)** techniques using **OpenCV** by leveraging a known planar object: a checkerboard pattern. The checkerboard serves as a reliable visual anchor that allows the system to establish a correspondence between the real world and a synthetic 3D scene.

The project focuses on camera calibration, pose estimation, and 3D reprojection to insert virtual objects into real video sequences. By estimating both camera intrinsics and extrinsics, virtual 3D objects can be rendered in a way that appears geometrically consistent with the physical scene.

---

## Objectives

- Discover and use the OpenCV computer vision library  
- Perform chessboard-based camera calibration  
- Estimate camera pose using Perspective-n-Point (PnP) methods  
- Build a basic augmented reality pipeline that overlays 3D objects on video  

---

## Dataset and Environment Setup

### Python Environment

Before running the code, activate the Python virtual environment:

```bash
source /opt/python-ensimag/bin/activate
```

### Dataset

Video sequences are provided on Ensimag machines at:

```
/matieres/5MMVORF/02-dataset/
```

To avoid unnecessary network load, videos can be copied locally (e.g., to `/tmp`).

To run the demonstration script:

```bash
python demoAR.py /matieres/5MMVORF/02-dataset/demo1.mp4
```

This command displays the video stream before any processing is applied.

---

## Methodology

### Camera Calibration and Pose Estimation

To insert virtual objects into real images, the camera parameters must be estimated:

- **Camera intrinsics** describe internal parameters such as focal length and optical center
- **Camera extrinsics** describe the camera position and orientation relative to the checkerboard

The pose estimation problem is formulated as a **Perspective-n-Point (PnP)** problem.

---

## Key OpenCV Functions

The project relies on the following OpenCV functions:

- `findChessboardCorners`: detects checkerboard corners in an image  
- `cornerSubPix`: refines corner positions to sub-pixel accuracy  
- `drawChessboardCorners`: visualizes detected checkerboard points  
- `calibrateCamera`: estimates camera intrinsic parameters and calibration  
- `solvePnPRansac`: estimates camera pose from 2D–3D correspondences  
- `projectPoints`: projects 3D points onto the image plane  

Additional details are available in the official  
[OpenCV documentation](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html).

---

## Pipeline Description

### Checkerboard Detection

The checkerboard is detected in each frame by:
- converting the image to grayscale
- detecting corner points
- refining their positions for increased accuracy
- visualizing the detected pattern

---

### Camera Calibration and Positioning

Using multiple detections across frames:
- 3D checkerboard coordinates are matched with 2D image points
- camera intrinsics are estimated
- camera pose is recovered for each frame

Reprojected points are used to validate calibration accuracy.

---

### Augmented Reality Rendering

With known camera parameters:
- 3D points of a virtual object (e.g., a cube) are defined in checkerboard coordinates
- these points are projected into the image
- OpenCV drawing primitives (`line`, `circle`, `drawContours`) are used to render the object

The result is a virtual object that appears rigidly attached to the checkerboard in the real scene.

---

## Extensions

The approach can be generalized beyond checkerboards. Instead of a known grid, arbitrary images can be used as anchors by detecting and matching keypoints:

- Feature detection with SIFT, SURF, or ORB
- Keypoint matching between reference image and video frames
- Use matched points to estimate camera pose
- Apply the same reprojection and rendering pipeline

This extension enables marker-less augmented reality applications.

---

## Conclusion

This project demonstrates a complete augmented reality pipeline based on classical computer vision techniques. By combining feature detection, camera calibration, pose estimation, and reprojection, realistic AR effects can be achieved using standard OpenCV tools.
