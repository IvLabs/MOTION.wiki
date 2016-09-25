##Minutes Of Meeting
* Objective and course to take for the walking
* GIT, C++, Architecture Sapan Surabhi Shalini, Basic geometry walking and static balancing
* Herculex motors
* 3 points and com
* Geometry based joint angles
* Between angles, interpolation
* Mapping from intermediate points to jointspace is nonlinear and links can be anywhere.
* This may or may not be stable in the polygonInternal motor error due to PID
* Send points at a frequency. EE is sinusoidal position, sample it using points  or gaussian.Objective: Framework on herculex
* Python to c++ design to implement.
* C++ for C programmers Video lectures and no assignments
* Template, abstract classes, virtual functions
* TasksMotors framework
* Rosnode which when sent theta, will send the whole vector
* Can obtain feedback and publish at some freq as a rosmsgChange the excel from blind to timeseries approx 50hz
* Within node a, interpolate from 1-3s and send at 100hz. Node b is sending to humanoid at freq 50hz, send from * node a to node b @ faster than 50hz, use rostime and roswhile rosok rosspin roslooprate to 100 or 50.
* Node a to b, any freq faster than 50hz//100hz.
* Run loop at 1kHz and rostime and then check frequency.Excel to node A, pass to nodeB @ high freq, b to bot@ 50, * A to b@ 100, give angles at frequency using rostime. Feedback node b @ 50hz, plot angles.
* Serial library for data over uart, tell someone to fprin tf over dev/usb
* Workflow division and division to unit functions.
* Tell about one note and schedulingMATLAB(Array of vectors, motors x time)-excel sheet- ROS
* 4s motion and 100hz, so interpolate in matlab and give to ROSChange to WIRED! No change of board.
* Ignores X server, Send data over Lan and wifi and analyze there.Demo: implement architecture and send angles to motors. Output== moving from a given set of angles. Timeseries! Create event of the demoWiki table for all meetings and link on hangout meeting, make mailing list and team contact list
