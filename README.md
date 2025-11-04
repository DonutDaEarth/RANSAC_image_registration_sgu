## From: Practical Machine Learning and Image Processing

This repository contains implementations and examples for **Image Registration using the RANSAC (Random Sample Consensus) Algorithm**.

---

## Overview

Image registration is the process of aligning two or more images of the same scene taken at different times, from different viewpoints, or by different sensors. RANSAC is a robust algorithm that can estimate a mathematical model from data containing outliers.

### Key Concepts

1. **Image Registration**: Aligning multiple images into a common coordinate system
2. **RANSAC Algorithm**: Robust model estimation in the presence of outliers
3. **Feature Detection**: Identifying key points in images (SIFT, ORB, AKAZE)
4. **Feature Matching**: Finding correspondences between images
5. **Homography Estimation**: Computing the geometric transformation between images

---

## What is RANSAC?

**RANSAC (Random Sample Consensus)** is an iterative method for robust parameter estimation:

### Algorithm Steps:

1. **Randomly sample** minimum number of points needed to fit model
2. **Fit model** to sampled points
3. **Count inliers** - points that fit the model within a threshold
4. **Repeat** for many iterations
5. **Select best model** with most inliers
6. **Refine model** using all inliers

### Why RANSAC for Image Registration?

- ✅ **Robust to outliers** - incorrect feature matches don't affect result
- ✅ **No prior outlier knowledge** needed
- ✅ **Widely applicable** - works with various features and transformations
- ✅ **Probabilistically complete** - finds solution with high probability

---

## Getting Started

### Prerequisites

Install required packages:

```bash
pip install opencv-python opencv-contrib-python numpy matplotlib
```

## Feature Detectors

### SIFT (Scale-Invariant Feature Transform)

- **Pros**: Highly distinctive, scale and rotation invariant
- **Cons**: Slower, patented (free for research)
- **Best for**: High-quality registration, complex scenes

### ORB (Oriented FAST and Rotated BRIEF)

- **Pros**: Very fast, free to use, rotation invariant
- **Cons**: Less robust to scale changes
- **Best for**: Real-time applications, simpler scenes

### AKAZE (Accelerated-KAZE)

- **Pros**: Good balance of speed and accuracy
- **Cons**: Moderate complexity
- **Best for**: General-purpose registration

---

## RANSAC Parameters

### `max_iterations` (default: 1000)

- Number of RANSAC iterations
- Higher → more likely to find best model
- Too high → slower computation

### `inlier_threshold` (default: 5.0 pixels)

- Maximum distance for point to be considered inlier
- Lower → stricter matching
- Higher → more tolerant to errors

### `min_inliers` (default: 10)

- Minimum number of inliers for valid model
- Ensures sufficient correspondences
- Depends on scene complexity

### `confidence` (default: 0.99)

- Probability of finding optimal solution
- Used for early termination
- Higher → more iterations potentially needed

---

## Results Interpretation

### Good Registration Indicators:

- ✅ Inlier ratio > 50%
- ✅ Smooth overlay alignment
- ✅ Low difference image intensity
- ✅ Consistent homography matrix

### Poor Registration Indicators:

- ❌ Inlier ratio < 20%
- ❌ Visible misalignment in overlay
- ❌ High difference image intensity
- ❌ Extreme homography values

---

## Notes

### When to Use Image Registration:

1. **Panorama creation** - stitching multiple images
2. **Medical imaging** - aligning scans from different times
3. **Remote sensing** - registering satellite images
4. **Motion tracking** - tracking objects across frames
5. **Image fusion** - combining multi-sensor data

### Advantages of RANSAC:

- Works well with 50%+ outliers
- Simple to implement
- Generally applicable
- Probabilistically reliable

### Limitations of RANSAC:

- Computational cost increases with outlier ratio
- No guarantee of global optimum
- Sensitive to parameter choice
- Requires good initial feature matches

---

## References

1. Fischler, M. A., & Bolles, R. C. (1981). _"Random sample consensus: a paradigm for model fitting with applications to image analysis and automated cartography"_. Communications of the ACM, 24(6), 381-395.

2. Lowe, D. G. (2004). _"Distinctive image features from scale-invariant keypoints"_. International Journal of Computer Vision, 60(2), 91-110.

3. Rublee, E., et al. (2011). _"ORB: An efficient alternative to SIFT or SURF"_. ICCV.

4. Alcantarilla, P. F., et al. (2013). _"Fast explicit diffusion for accelerated features in nonlinear scale spaces"_. BMVC.

---

## License

This code is for educational purposes as part of the "Practical Machine Learning and Image Processing" coursework.

---

## 👨Author

Created for Pattern Recognition & Image Processing Course  
7th Semester, SGU
