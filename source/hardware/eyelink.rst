.. _eyelink:

Using EyeLink with PsychoPy
=================================================

This page contains the information specific to setting up an EyeLink eye tracker with PsychoPy. For the general steps (installing the plugin, adding eye tracker components and saving your data), see :ref:`eyetracking`.

When setting up your EyeLink you will first need to make sure you have the following set up:

1. An "Experiment" computer (this is the computer the experiment is run on) - set the IP address of this computer to **100.1.1.2**.
2. A "Host" computer (this is the computer where the EyeLink software runs) - set the IP address of this computer to **100.1.1.1**.
3. In your PsychoPy `Experiment Settings > Eyetracking` ensure you have `SR Research` selected, and in the IP address use **100.1.1.1** (the IP of the host computer).

Before any communication can happen between the eye tracker and your experiment, the two computers must be connected via an ethernet cable and you need to check the two devices can communicate with one another.

You can check the connection by opening the command prompt/terminal on the experiment computer and typing :code:`ping 100.1.1.1`

If the connection is successful, you will see that the pings are successfully returned. If you have trouble connecting at this phase you will want to troubleshoot by searching the returned error message.

Sometimes different eye tracking systems will have their own set of "screens" or "protocols" that they present. These are independent of what we can currently control from PsychoPy, which means that if you have made your experiment using MouseGaze, then move to the lab with the EyeLink and change the eye tracker to SR Research, the instructions that you see at the start of the calibration may appear a little different to what you were expecting!

The general protocol you will see is shown below.

.. figure:: /images/eyelink_calibration_flow.png

    The set of screens that will appear on your experiment presentation screen during calibration/validation, and what to press when. If pressing the Escape key does not work, try pressing the 'O' key.

For further information about EyeLink installation and use, look at `SR Research's learning resources <https://www.sr-research.com/support-options/learning-resources/>`_.
