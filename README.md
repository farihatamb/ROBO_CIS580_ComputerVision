# Jianbo Shi-a LeBeouf

## Installation instructions
1. Upload notebook to Google Colab

2. Download source files ('68.dat', editedShia.mp4, jianbo.mov) to your target folder:  https://drive.google.com/drive/folders/1X3Bfy_S8x52fbtGIddHIaSLpeNBQIPL1?usp=sharing

3. Change drive mount point in notebook to reflect source file location

4. Change the 'PREDICTOR_PATH' variable to reflect '68.dat' location, including the file itself. If the whole Source_Files folder was downloaded and the files are still located inside of it, 'PREDICTOR_PATH' = "/content/drive/Shareddrives/CIS 581 Final Project/Source_Files/68.dat" 

5. Change the 'VIDEO_PATH' variable to reflect the location of the folder that the source videos are contained in with a '/' at the end. If the whole Source_Files folder was downloaded and the files are still located inside of it 'VIDEO_PATH' = "/content/drive/Shareddrives/CIS 581 Final Project/Source_Files/" 

6. In the Cell under '(3) Put Professor Jianbo's face onto Shia's body', change the 'name_to_save_as' variable to a string (with .mp4 at the end) of the title you want to save the final video as.

7. In the Cell under '(4) Put Shia's face onto Professor Shi's body', change the 'name_to_save_as' variable to a string (with .mp4 at the end) of the title you want to save the final video as.

8. Run the notebook.

9. The final swapped face videos should be in the same folder as the source videos.


## Implementation details

1. Frames are read in one by one from both video files.

2. The position of a face in the source video and target video are found using dlib's frontal face detector.

3. The location of landmarks on both faces are calculated using a 68 point landmark model.

4. A convex hull is computed of each face for extraction.

5. The Delaunay Triangulation of the 68 points inside the convex hull are computed, and an affine transformation between the triangles on the source face and target face are calculated.

6. Pixels are swapped using the affine transformation and seamless cloning is used to blend skin tones.

7. Frames with swapped faces are compiled into two output video files.
