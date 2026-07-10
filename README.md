# Video Content Filter using PCA

This is a small Flask project for checking a video frame by frame. The idea is simple:

1. take frames from the uploaded video
2. resize each frame
3. convert it into pixel features
4. reduce the features using PCA
5. pass the reduced features into a classifier

The project marks the video as suspicious if one or more sampled frames cross the selected risk limit.

PCA is used for dimensionality reduction. It is not the part that understands whether something is wrong in the frame. The trained classifier does that part after PCA.




For better results, use frames taken from the same kind of videos the app will check later. A very small dataset will run, but the predictions will not be reliable.

## Dataset used for this project

A simple dataset choice is the Kaggle **Real Life Violence Situations Dataset**:

It has video clips grouped as violence and non-violence, so it matches this project better than a random image dataset.


Then extract frames for training:



Upload a video and scan it. The JSON result shows the highest risk frame and all sampled frame predictions.


