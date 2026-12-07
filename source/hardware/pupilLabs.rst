.. _pupillabs:

Using Pupil Labs Neon with PsychoPy
=================================================

This page contains the information specific to setting up a Pupil Labs Neon eye tracker with PsychoPy. For the general steps (adding eye tracker components and saving your data), see :ref:`eyetracking`.

Connect Neon to PsychoPy
-------------------------------------------------------------

Set up the devices
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Connect the Neon glasses to the phone running the Neon Companion app (not to the experiment computer).
* Connect the phone and experiment computer to the same Wi-Fi network.
* Avoid strong screen reflections and glare, which can reduce tracking quality.

Install and configure the PsychoPy plugin
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* In PsychoPy Builder, open `Tools > Plugins/packages Manager`, find "Pupil Labs" in the plugin list and select `Install`.
* Close and re-open PsychoPy Builder.
* Open Experiment Settings (cog icon) > `Eyetracking` and select `Pupil Labs Neon (iohub)`.
* In the Neon Companion app, open `Stream to Monitor` (top-right corner) and enter the displayed IP address and port in PsychoPy.

.. figure:: /images/pupilLabsSettings.png

    The Eyetracking tab of Experiment Settings with Pupil Labs Neon selected, showing where to enter the Companion address and port.

Components added by Pupil Labs
-------------------------------------------------------------

* The Pupil Labs plugin also brings additional components to the eye tracking section of the Components Panel, including April Tags and event markers.
* See the `Pupil Labs page <https://docs.pupil-labs.com/neon/data-collection/psychopy/>`_ for descriptions of these components.

.. note::
    You can use either the Pupil Labs event markers or the general `Eyetracker Marker component <https://psychopy.org/builder/components/EyetrackerMarkerComponent.html>`_ to write a text marker to the hdf5 file.

Example workflow
-------------------------------------------------------------

.. figure:: /images/pupilLabsWorkflow.png

    An example Pupil Labs Neon experiment in Builder.
