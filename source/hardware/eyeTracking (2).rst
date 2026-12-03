.. _eyetracking:

Communicating with an Eye Tracker
=================================================

PsychoPy has components that allow you to connect and communicate with eye trackers directly from Builder - without any code! These steps will guide you through how to set up, calibrate, and record from your eye tracker. You can also see our `YouTube tutorial <https://www.youtube.com/watch?v=f6uNKBFN82o>`_.

.. note::
    To follow these steps, we recommend using a PsychoPy 2022 version or newer (ideally 2026 onwards).

Step one: Select your plugin
-------------------------------------------------------------
PsychoPy supports many of the commonly used eye trackers (EyeLink, Tobii, Pupil Labs, Gazepoint, EyeLogic and more). To use your eye tracker, you will first need to install the corresponding plugin. To install a plugin, follow these steps:

* Under the `Tools` tab, select `Plugin/packages Manager`, or select the `Get More` icon in the Components Panel.
* Find your eye tracker in the plugins list and select `install`.

.. figure:: /images/PluginsAndPackagesManager.png

Once plugin installation is complete, restart PsychoPy.

.. note::
    The `SR Research` option is also known as `EyeLink`, so if you have an EyeLink device, this is the option to choose.

If you need to install a plugin from a file (e.g. a .whl file):

* In the Plugin and Packages Manager, select the `Packages` tab.
* At the bottom left of the window, select whether you would like to install from a file or via the PIP terminal.
* Select the relevant file or run a PIP install.
* Restart PsychoPy to use the newly installed plugin.

To find out more about plugins, visit the PsychoPy `plugins website <https://plugins.psychopy.org/basics.html>`_.

.. _eyetrackerSetup:

Step two: Set up your eye tracker
-------------------------------------------------------------
When you've installed your plugin and restarted PsychoPy, you need to tell your experiment to use your eye tracker. Go to `Experiment Settings`, select the `Eyetracking` tab, and select your eye tracker from the drop-down menu. Following this, a set of options that are specific to that device will appear, such as the model and serial number of your device.

For device-specific connection and setup instructions, see the following pages:

* :ref:`EyeLink <eyelink>`
* :ref:`Tobii <tobii>`
* :ref:`Pupil Labs <pupillabs>`

Running an eye tracking experiment without an eye tracker (MouseGaze)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
If you want to test out your eye tracking experiment but don't have an eye tracker with you, you can select `MouseGaze` in the Experiment Settings `Eyetracking` tab. This will allow your mouse cursor to act as a gaze pointer on your screen and so allow you to simulate eye movements without using an eye tracker. Then, when you're ready to use your eye tracker, you can just select it from the Experiment Settings and run your experiment in the same way.

.. figure:: /images/mouseGaze.png

When using MouseGaze, the following options are available:

* Choose which mouse button you'd like to use to simulate blinks by clicking on the boxes.
* The `Move Button` option allows you to select whether PsychoPy monitors your mouse movement continuously, or just when you press and hold one of the mouse buttons.
* The `Saccade Threshold` is the threshold, in degrees of visual angle, before a saccade is recorded.


Step three: Add eye tracker components to your Builder experiment
--------------------------------------------------------------------
You can find the eye tracker components in the eye tracker section of the Components Panel on the right-hand side of the Builder window. Some eye trackers will also add their own specific components; however, all eye trackers should also work with PsychoPy's general components, which include Calibration, Validation, Eyetracker Record and Region of Interest (ROI). Here we will walk through these general components - however, you can find guidance on eye tracker-specific components in the device-specific pages listed in :ref:`Step two <eyetrackerSetup>`.

Calibration and validation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* It's vitally important that you calibrate and validate your eye tracker. To do this, you will use two standalone components: **Eyetracker calibrate** and **Eyetracker validate**. Note that different eye trackers may run calibration slightly differently; for example, this is not necessary for Pupil Labs - here you can use the April Tag or April Tag Frame components.
* These are a little different from other components in that they form a routine all on their own (a `"standalone routine" <https://devdocs.psychopy.org/builder/routines.html#routines>`_). You'll need to add them in right at the start of your experiment Flow.
* The `Eyetracker calibrate component <https://psychopy.org/builder/components/EyetrackerCalibrationRoutine.html>`_ has all of the options you would expect from an eye tracker calibration:

.. figure:: /images/eyeCaliBasic.png
    :scale: 20%

    Set the basic properties of the calibration routine here. The `Basic` tab allows you to choose how many target points you'd like to use for calibrating the eye tracker, and whether or not those targets appear in random locations.

.. figure:: /images/eyeCaliTarget.png
    :scale: 20%

    Set the properties of the target on this tab. The `Target` tab has options for setting the specific format of your calibration target.

.. figure:: /images/eyeCaliAni.png
    :scale: 20%

    This tab allows you to set the properties of the target animation, such as how much it will expand and how long it will be on the screen for. Set the `Progress Mode` to 'time' if you'd like the target to change positions after a certain amount of time, or to 'space key' if you'd like it to change position when the space key is pressed.

* The `Eyetracker validate component <https://psychopy.org/builder/components/EyetrackerValidationRoutine.html>`_, you'll notice, is pretty much identical to the calibration component - that's because it will use the calibration information to present the same screen to the participant to cross-check the recorded gaze position with the calibrated gaze position.
* The Eyetracker validate component will then show the offset between the recorded and calibrated gaze positions. You'll want these to be as close as possible to ensure that your eye tracker is recording gaze accurately.

Recording
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* The next component to add is the `Eyetracker Record component <https://psychopy.org/builder/components/EyetrackerRecordComponent.html>`_, as this starts and stops the eye tracker recording. Usually, you would add this component to your instructions routine or something similar, so that your eye tracker is set off recording before your trials start, but you can add them in wherever makes sense for your experiment:

.. figure:: /images/eyeRecord.png

    You can choose whether you want this component to just start your eye tracker recording, just stop the recording, or whether you want the component to start the recording and then stop it after a certain duration.

.. note::
    If you've started the eye tracker recording at the start of your experiment, be sure to add in another eye tracker record component at the end of your experiment to stop the recording too!

Regions of interest (ROIs)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* The **ROI component** allows you to record eye movements in relation to specific areas of the screen. For example, you could define an ROI around an image, a particular object, or an area of text to investigate whether participants look at it, how often they look at it, and how long they spend looking at it.
* ROIs can be used for two main purposes:

  1. **Measuring visual attention**

     * Number of looks: the number of times a participant looks towards the ROI
     * Dwell time: the amount of time a participant spends looking within an ROI (can be calculated using look onset and offset times)
     * Look onset: the time at which a participant begins looking within an ROI
     * Look offset: the time at which a participant stops looking within an ROI

  2. **Creating gaze-contingent experiments**

     * Here, the experiment would respond to the participant's eye movements.
     * For example, you could configure an experiment so that a trial ends when a participant looks at a particular target, a stimulus appears when a participant looks towards a specific region, or a trial ends when a participant looks away from a particular region.

* The ROI component is defined in the same way as a polygon component. You can therefore define the shape of the ROI and set the position and size trial-by-trial via your conditions file, just like any other component.
* You can choose the options that fit the needs of your experiment. Here, the component is set such that when a participant looks at a circular target for at least 0.1s (set by the min look time), the trial will end:

.. figure:: /images/eyeROI.png

* On the `Layout` tab of the ROI component, you set the position and size of the ROI in the same way as you would set the position of any visual component:

.. figure:: /images/eyeROIPos.png

Event markers
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* `Eyetracker marker components <https://psychopy.org/builder/components/EyetrackerMarkerComponent.html>`_ can be added to add event markers to the eye tracking data. This is useful for identifying important events during an experiment, such as the beginning of a trial, the presentation of a stimulus, or the participant's response.

  * In the component settings, you can specify the text you want to record as an event marker (e.g., `trial_start`), the category (an optional label that can be used to group or organise event markers) and when to send the event marker during the routine.
  * This event marker will appear in the `experiment > messageevents` section of the hdf5 file.

.. figure:: /images/eyeMarker.png


What about the data?
--------------------------------------------------------------------
* The eye tracking data from the ROI will be saved in your usual data file. Extra columns are created and populated by PsychoPy, depending on what you've asked to record. Columns can include:

  * Device time (timestamp generated by the recording device)
  * Logged time (timestamp indicating when the data was logged or received by the recording system)
  * Time (timestamp associated with the recorded data)
  * Confidence interval (uncertainty information associated with the recorded measurement)
  * x, y, and z coordinates for both left and right gaze positions
  * x, y, and z coordinates of the left and right eyes' positions relative to the eye tracking camera (`eye_cam`)
  * Angle measurements associated with both left and right eyes (`angle_x` and `angle_y`)
  * Raw coordinate measurements for both eyes before processing or transformation
  * Pupil measurements (e.g., diameter)
  * Pixels-per-degree (ppd) for both eyes in horizontal (x) and vertical (y) directions
  * Horizontal (x) and vertical (y) gaze velocity for both eyes

* In the example below, the trial ended when a participant looked at a target on the screen. You can see what each column represents in the figure below:

.. figure:: /images/eyeData.png
    :scale: 20%

    The data output will vary according to what you've asked PsychoPy to record about gaze.

* PsychoPy also provides the option to save your eye tracking data as a HDF5 file, which is particularly useful if you are recording a large amount of eye tracking data, such as gaze position on every frame for example.
* To save eye tracking data as a HDF5 file, just click on the Experiment Settings icon, and in the `Data` tab check the box next to `Save hdf5 file`.
* HDF5 files can be inspected using free software such as `HDFView <https://www.hdfgroup.org/>`_ or, alternatively, you can extract data from your HDF5 files using the Python h5py library. For example, in PsychoPy Coder, the code below could be used to write data stored in a HDF5 file to a CSV using a combination of h5py and pandas::

    import h5py
    import pandas as pd

    filename = "data/becca2_becca_track_2022-12-12_17h36.27.977.hdf5"
    id = filename.split("/")[1].split("_")[0]
    with h5py.File(filename, "r") as f:

        # get the list of eyetracker measures available in the hdf5
        eyetracker_measures = list(f['data_collection']['events']['eyetracker'])

        for measure in eyetracker_measures:
            print('Extracting events of type: ', measure)
            data_collection = list(f['data_collection']['events']['eyetracker'][measure])
            if len(data_collection)>0:
                column_headers = data_collection[0].dtype.descr
                cols = []
                data_dict = {}
                for ch in column_headers:
                    cols.append(ch[0])
                    data_dict[ch[0]] = []

                for row in data_collection:
                    for i, col in enumerate(cols):
                        data_dict[col].append(row[i])
                pd_data = pd.DataFrame.from_dict(data_dict)
                pd_data.to_csv(id+'_'+measure+'.csv', index = False)
            else:
                print('No data for type', measure, ' moving on')

Finally, you could plot data from the above, for instance, as a heatmap::

    import pandas as pd
    import matplotlib.pyplot as plt
    import numpy as np

    filename = '2_BinocularEyeSampleEvent.csv'

    # read as pandas dataframe
    data = pd.read_csv(filename)

    # convert pandas arrays to no arrays
    x = data['left_gaze_x'].to_numpy()
    y = data['left_gaze_y'].to_numpy()

    # remove nan values
    x = x[~np.isnan(x)]
    y = y[~np.isnan(y)]

    # plot x and y values as a heat map
    heatmap, xedges, yedges = np.histogram2d(x, y, bins=50)
    extent = [xedges[0], xedges[-1], yedges[0], yedges[-1]]

    # show the plot
    plt.clf()
    plt.imshow(heatmap.T, extent=extent, origin='lower')
    plt.show()

.. note::
    Remember to edit the file name and path information to access the relevant file on your device. See our `YouTube tutorial <https://www.youtube.com/watch?v=KpLX4rbCm40>`_ for more.

If there is a problem - We want to know!
-------------------------------------------------------------
If you have followed the steps above and are having an issue, please post details of this on the `PsychoPy Forum <https://discourse.psychopy.org/>`_.

We are constantly looking to update our documentation so that it's easy for you to use PsychoPy in the way that you want to. Posting in our forum allows us to see what issues users are having, offer solutions, and to update our documentation to hopefully prevent those issues from occurring again!
