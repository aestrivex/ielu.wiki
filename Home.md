### Installation and caveats

This is a basic tutorial for the functionality in gselu.

gselu stands for grids and strips electrode localization utility. The purpose of the program is to semi-automatically sort and extract the electrode locations for surface grids and strips, as well as for depth leads, so the name is effectively historical.

However, a lot of the interesting algorithms that exist to determine the structures hit from the trajectory of the depth electrodes, are not implemented at all in gselu, reflecting its emphasis.

To run gselu requires a scientific python distribution such as anaconda or canopy. In addition, we depend on the open source python libraries pysurfer, nibabel, and mne-python (which you can install with tools such as `pip` and `easy-install` into a scientific python distribution). Using the martinos center's cluster python installation satisfies this requirement (but set the environment variable ETS_TOOLKIT='qt4' on the cluster).

If you use any installation of anaconda, you should set the environment variable ETS_TOOLKIT='qt4'. It may also be helpful to set the environment variable QT_API which can be either 'pyqt' or 'pyside'. By default, canopy uses pyside, but this sometimes causes dependency problems with the python installation.

### Basic usage

Gselu basically takes two inputs: a CT image (in an image format nibabel can read such as .nii.gz or .mgz), and a freesurfer reconstruction (Note that gselu needs write permission to the freesurfer reconstruction as it will create some surface transformation files).

Shown below is the main GUI. The CT image is specified in the box labeled "Ct scan" and the freesurfer reconstruction is specified in the boxes labeled "Subjects dir" and "Subject." The SUBJECTS_DIR and SUBJECT environment variables can alternately be set and these boxes will be populated automatically.

![](http://techhouse.org/~nietzsche/gselu/gselu_blank.png)

The main pipeline in gselu is accessed by clicking "run pipeline". What this does is:
* __Automatically extract the candidate electrode locations from the CT image.__ This is done by applying a threshold (which is set to a default intensity value but can and should be changed in the parameters menu) and then applying a simple spherical binary erosion kernel, and setting the candidate electrode locations as the center of mass of all suprathreshold clusters which result.
* __Automatically register the CT and structural MR images__ using freesurfer's `mri_robust_register` which has an undocumented option to use minimize normalized mutual information as its global cost function. This does not always work perfectly, see the section on registration errors below.
* __Use the registration matrix generated above to register the brain mask to the CT image and discard any candidate electrodes outside of the brain.__
* __Automatically sort the electrodes into candidate grids and strips by using a priori information about the grid geometry.__ The grid geometry must be specified in the "Electrode geometry" boxes on the GUI, as shown in the above. Clicking on the arrows will allow you to add more or fewer grids to this list. It is okay to not specify all of the grids here, they will just not be sorted automatically. The algorithm to sort the electrodes into geometrically plausible grids is an algorithm we developed which incorporates information about the grids' local geometry -- that is, it expects an rectangular NxM grid with a fixed distance f between electrodes, with right angles. The algorithm iterates through the candidate electrode locations and greedily add electrodes to the grid whenever they satisfy the distance and angle conditions, with some tolerance parameters.
* __Use freesurfer's conventions to translate the sorted electrodes to the surface space and use the Dykstra et al. 2012 algorithm to snap these electrodes to plausible surface coordinates.__
* __Visualize the sorted grids and strips using mayavi and pysurfer__. Visualizations of the electrodes in the space of the surface, in snapped-to-surface coordinates, and in the space of the CT image are shown. The geometrical relationships can sometimes be more easily seen in the space of the CT image.
* __Edit the sorted grids and strips__. In case the algorithms to automatically sort and extract the grids and strips did not work perfectly, the user can interactively adjust the solution before saving the output to a montage file.

An example of the completed pipeline is shown below:

![](http://techhouse.org/~nietzsche/gselu/gselu_main.png)

As you can see, for this subject the procedure works pretty well, at least on this particular subject. However, there are some minor errors. While we intend to develop some semi-automated corrections for these errors, the main purpose of our program is to provide an interactive GUI to allow the user to quickly identify and correct these errors.

Where the gui says "add/remove electrodes from", we select the drop down menu and select a grid. When you select a grid, the software will show you which grid it is talking about by indicating the color and geometry of that grid:

![](http://techhouse.org/~nietzsche/gselu/gselu_gridchange.png)

When a grid is selected, you can add points to that grid by clicking on them in the 3D image.

You can also assign the electrode names to the electrodes in the image by clicking on "Label manually".

The easiest way for me to demonstrate this functionality is with a short video:

https://www.youtube.com/watch?v=ooFYdK1LR0k

####Automatic labeling
We have added some experimental functionality that allows for the labeling to be done more automatically. Instead of specifying the label names for each electrode, you will only specify the label stem and three of the grid's corners. Corner 1 should be adjacent to corner 2 and corner 3, while corners 2 and 3 should be opposite one another.

If the strip geometry is 1xN, specifying three corners does not make sense. However, you should still specify three points. Corners 1, 2 and 3 should be the first three points starting from one endpoint of the line, such that corner 1 is at the endpoint, and the entire strip looks like `(C1,C2,C3,....)`. If the 1xN strip has fewer than three electrodes, specifying three points in the line is of course impossible, and manual labeling should be used instead.

After automatic labeling, do click on the manual labeling window to examine the automatically assigned labels and make sure they look correct. In our testing it was pretty common for the program to get the solution almost right but to still make a few errors when reconstructing the geometry.

###### Naming convention
Currently there are only two naming conventions, for use with a grid and line. The "default" naming convention assumes that successive rows in a grid are increasing in number. The "line" naming convention assumes a 1xN strip. We obviously have the possibility in mind of adding additional possible naming conventions to deal with certain types of grids we have not seen yet.

###### First axis
"Standard" means, electrode numbers increase along the longer side first. That is, in an 8x6 grid with prefix "GR" such that the electrode names are of the form "GR1".."GR48", the electrode "GR8" is in the position (8,1) and not (2,2). To increase electrode numbers along the shorter side, use the "inverse" naming convention instead. When the grid is an NxN grid, the longer side is considered the axis of corner 1-corner 2, and the shorter side is the corner 1-corner 3 axis. The first axis parameter is irrelevant when specifying a line.

### Registration error

The registration procedure we use does not always work. Here is one subject in which it failed:

![](http://techhouse.org/~nietzsche/gselu/badreg.png)

The CT is shown in purple, while the MRI is shown in grayscale. If you look carefully, you can see that they do not align. The most prominent purple lines show the position of the skull, which is not aligned with the position of the skull in the MRI.

This view is shown with freeview, bundled with freesurfer, simply showing the CT image registered to the MR space overlaid on the MRI.

The most problematic area of the automated procedure so far is the registration quality between the CT and MR images, which produced something unusable for a number of subjects we tested. Thus, if your electrodes look like they are completely in the wrong place, check the registration quality first. If you have a better registration matrix using more sophisticated methods, you can specify the exact registration matrix (which should be a matrix that numpy reads as either .npy or .txt) in the GUI (this might be buggy).

There is a large body of literature that describes how to do this problem, in theory. We are examining many of these solutions, but the math in many of them is quite complicated and it seems to us that the robustness of this technique is not perfect across all of these methods.

We know that the registration is very sensitive to the quality and slice thickness of the CT image. Additionally we think -- we are guessing -- that the error is most prominent in CT images where the electrodes cause a significant streaking artifact. We are examining other algorithms that might fix this problem.

### Depth Electrodes

gselu was built with surface grids and strips in mind, to use the snapping algorithm described in Dykstra et al. (2012). However in practice we will need to deal with depth electrode strips as well. We have developed a clunky workaround for the time being, see the "snapping enabled" option in the settings dialog. Disabling this option, will turn off the snapping so that the depth electrodes can be localized in volumetric space. These electrodes will be saved to labels with the correct RAS coordinates in volume, and with a placeholder surface vertex which means nothing.

If a patient is implanted with both surface and depth electrodes, there is currently no way to localize both of them at the same time inside gselu. You will have to localize the surface electrodes with the snapping enabled, and then disable the snapping to localize just the depth electrode strips. Note, running in one mode or the other will not stop the program from trying to fit the other type of strip geometry, but it will prevent the program from outputting the correct surface or volume coordinates for these strips, and may also result in depth electrodes being snapped to the surface for visualization.

For now, this workaround makes it so that this problem is solved, and I will not be working on it until I have time or I hear from somebody using the software that this is an annoying problem which should be fixed.

### Parameters and settings

Changing the default settings may be necessary. The settings window shows a lot of text trying to explain what the various parameters do, but here is some more detail and practical usage.

![](http://techhouse.org/~nietzsche/gselu/parameters.png)

##### CT threshold
This controls the threshold used to extract electrodes from the CT image. I haven't figured out a good way to automatically determine this value across images -- some people suggested things like "3 standard deviations above the mean value of the CT image." Unfortunately, the CT images vary extensively in their contrast quality and consequently this type of formula didn't work at all. Consequently, I recommend to check the CT images manually, and pick a value that is lower than the maximum intensity of the electrodes, but higher than almost all of the skull (including lots of noise from the skull at the very least causes the visualization to become cluttered and will often cause the sorting procedure to fail).

##### Snapping enabled
Deselecting this entirely turns off the snapping procedure described in (Dykstra et al. 2012). The electrode positions are thus present in Freesurfer RAS space, but not guaranteed to be a point on the pial surface. The purpose of this at the present time is the localization of depth electrodes. Label files can still be created for these electrodes. These label files will output the correct coordinates of the electrode in RAS, but will contain one vertex as with surface electrodes. Specifically, that vertex will be the meaningless placeholder lh vertex #0. It is suggested to only use this for depth electrode strips.

##### Number of steps
This controls the number of iterations used in the snapping algorithm described in (Dykstra et al. 2012). This number is not necessarily comparable to other implementations of this algorithm in other packages. In order to minimize the global cost function described in that paper, I use a simulated annealing algorithm with a specific (currently hard-coded) cooling schedule, which is a little different from the MATLAB implementation described in the paper which as best I can tell just uses a generic quadratic programming solver. If the points appear not to be aligned on the surface in an organized way, one option is to increase the number of iterations (however -- if the number of electrodes is very large it may not be enough to simply increase the number of iterations, it may additionally be necessary to adjust the parameters controlling the entire cooling schedule which could be added to this panel at some point. This is the kind of thing I hope to determine with more testing.) For testing, I set the number of iterations to be low so that the program runs faster even if the spatial accuracy is bad.

##### Delta
This "delta" parameter is the fitting parameter that I found to be the most important. What it does is, when
trying to automatically determine the local grid geometry, there are several constraints having to do with angles and distances to known candidate points. The distance constraint is that the distance `d` between candidate electrodes, must be as follows: `f*(1-delta) < d < f*(1+delta)`, where f is the program's estimate of the fundamental distance between the electrodes on the individual grid being fit. Tweaking this parameter might provide better results, especially if you can see that the grid organization is either very ordered, or very erratic.

##### Epsilon, Rho, Deformation constant
I suggest to not touch these.