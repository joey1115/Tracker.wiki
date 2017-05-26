# Structure of folders and files
## 1.	…/Tracker: Work directory
a.	…/Tracker/main.m: Hold the main program
b.	…/Tracker/importVideo.m: Import videos
c.	…/Tracker/trackFill.m: Complete tracks
d.	…/Tracker/spermTrack.m: Track sperms
e.	…/Tracker/near.m: Calculate nearest neighbors
f.	…/Tracker/getData.m: Get measurements
g.	…/Tracker/edit_img.m: Edit the image sequency
h.	…/Tracker/area_sum.m: Calculated the sum of sperms’ area
i.	…/Tracker/boundries.m: Get the boundaries of the sperms
j.	…/Tracker/centroid.m: Calculate centroid of sperms
k.	…/Tracker/eccentricity.m: Calculated the eccentricity
l.	…/Tracker/gui2.m: GUI
m.	…/Tracker/gui2.fig: GUI
n.	…/Tracker/image_processing_main.m
o.	…/Tracker/modify_RW.m
p.	…/Tracker/region.m
## 2.	…/Tracker/Source: Contain videos of sperms
## 3.	…/Tracker/Data: Data
## 4.	…/Tracker/Data/<ID_of_Data>: ID
a.	…/Tracker/Data/<ID_of_Data>/track.mat: Tracks’ infomation
b.	…/Tracker/Data/<ID_of_Data>/Centroid.mat: Centroids of sperms
c.	…/Tracker/Data/<ID_of_Data>/data.mat: Measurements
d.	…/Tracker/Data/<ID_of_Data>/number_mark: No. of marked sperms
e.	…/Tracker/Data/<ID_of_Data>/number_move: No. of moving sperms
f.	…/Tracker/Data/<ID_of_Data>/number_no_move: No. of dead sperms
## 5.	…/Tracker/Data/<ID_of_Data>/images: Hold the images
## 6.	…/Tracker/Data/<ID_of_Data>/images/edited: Hold edited images
a.	…/Tracker/Data/<ID_of_Data>/images/edited/<integer>.jpg: images
b.	…/Tracker/Data/<ID_of_Data>/images/edited/img_seq.mat: Contain data of the image sequence
## 7.	…/Tracker/Data/<ID_of_Data>/images/edited/five_track: Hold images of last five points of tracks
a.	…/Tracker/Data/<ID_of_Data>/images/edited/five_track/<integer>.jpg: Images
b.	…/Tracker/Data/<ID_of_Data>/images/edited/five_track/five_shuttle_out.avi: Video of five_point tracks
## 8.	…/Tracker/Data/<ID_of_Data>/images/edited/mark: Hold images of marked sperms
a.	…/Tracker/Data/<ID_of_Data>/images/edited/mark/<integer>.jpg: Images
b.	…/Tracker/Data/<ID_of_Data>/images/edited/mark/mark.avi: Video of marked sperms
## 9.	…/Tracker/Data/<ID_of_Data>/images/edited/track: Hold images of full tracks
a.	…/Tracker/Data/<ID_of_Data>/images/edited/track/<integer>.jpg: Images
b.	…/Tracker/Data/<ID_of_Data>/images/edited/track/shuttle_out.avi: Video of tracks
## 10.	…/Tracker/Data/<ID_of_Data>/images/origin: Hold original images
a.	…/Tracker/Data/<ID_of_Data>/images/origin/<integer>.jpg: images
b.	…/Tracker/Data/<ID_of_Data>/images/origin/img_seq.mat: Contain data of the image sequence
# How to use
Testing environment: Microsoft Windows 10 and MATLAB (2016b or 2017a)
Doesn’t work with MATLAB 2014a, 2014b, 2015a, 2015b
## Steps:
1.	Run main.m with MATLAB
2.	Move the cursor to the first section, “Initialization”. (Sections are separated by “%%”)
Parameters:
ID: <ID_of_Data>
Outputs:
	Folders
3.	Run this section by clicking  or pressing “Enter” + “Ctrl”
4.	Move the cursor to the second section, “Edit image sequence”, and run the section
Parameters:
ID: <ID_of_Data>
Name: Name of the video file
Outputs:
	img_seq.mat
	original images
	edited images
5.	Move the cursor to the next section, “Image processing”, and run the section
6.	GUI shows up. Enter the threshold and click   to see the result
 
7.	Two buttons show up on the bottom of the window. If results is satisfied, click “Yes”, otherwise, click “No”
Parameters:
ID: <ID_of_Data>
Outputs:
	centroid.mat
 
8.	Move the cursor to the next section, “Mark sperms”, and run the section
Parameters:
ID: <ID_of_Data>
Outputs:
	Images and the video of marked sperms
9.	Move the cursor to the next section, “Tracking”, and run the section
Parameters:
ID: <ID_of_Data>
f: Sampling frequency
lim: For nearest neighbor procedure
err: Maximum error
cof: Tracking filter coefficients
file: Range of file names
skip: Maximum gap
Outputs:
	track.mat
10.	Move the cursor to the next section, “Display tracks”, and run the section
Parameters:
ID: <ID_of_Data>
Outputs:
	Images and the video of full tracks
11.	Move the cursor to the next section, “Five-point track”, and run the section
Parameters:
ID: <ID_of_Data>
len: Length of tracks to display
Outputs:
	Images and the video of five-point tracks
12.	Move the cursor to the next section, “Number of marked sperms”, and run the section
Parameters:
ID: <ID_of_Data>
Outputs:
	number_mark.mat
plot
13.	Move the cursor to the next section, “Number of moving sperms”, and run the section
Parameters:
ID: <ID_of_Data>
Outputs:
	number_move.mat
plot
14.	Move the cursor to the next section, “Number of sperms have no movement”, and run the section
Parameters:
ID: <ID_of_Data>
Outputs:
	number_no_move.mat
plot
15.	Move the cursor to the next section, “Number of high motility sperms”, and run the section
Parameters:
ID: <ID_of_Data>
Outputs:
	plot
16.	Move the cursor to the next section, “Number of sperms with linear movement”, and run the section
Parameters:
ID: <ID_of_Data>
Outputs:
	num_linear
	 
