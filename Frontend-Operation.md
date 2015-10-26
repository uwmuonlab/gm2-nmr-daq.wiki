## Laser Tracker

Here's what you need to know to operate the laser tracker:

### Equipment Photos

Laser Tracker Monument

![Laser Tracker](http://imgur.com/07owTNA)
![](http://imgur.com/07owTNA)

![Full Setup (Log in to Elog to see)](https://muon.npl.washington.edu/elog/g2/General+Field+Team/151007_122229/full_setup.jpg?lb=General+Field+Team)

Servo Motor Panel:

![API T2 Front Panel (Log in to Elog to see)](https://muon.npl.washington.edu/elog/g2/General+Field+Team/151007_122340/API_T2_front_panel.jpg?lb=General+Field+Team) 

### Operation Steps

1. Turn on Servo Motor to operate. We generally leave the other laser tracker power ON because it takes a very long time (hours) to stabilize.  The servo power button is the left toggle on the front panel (see photo. the I should be pressed.
1. On the Windows desktop, open the g-2 Mapping folder
1. Double click Layout_target.xit. SA (Spatial Analyzer) should open -- you may see some data points on the screen. 
1. On the left panel, expand the "instruments" menu
1. Right Click on 0-API Tracker II (Live) and select "Run Interface Module and Connect". The Laser will align itself to a home position, with the reflecting sphere on the center monument.  This step may take 30-60 seconds.
1. A panel on the right will pop up called "Instrument Docking Bar", which has some colored indicators to tell you whether the laser has locked onto a target. This should be Red or Green.
1. From here select the "Scripts" folder from the top menu bar, and choose "Run Measurement Plan"
1. There will a popup with various MPs (measurement plans). Ours is called "Buttons.mp"
1. A panel of 4 options will pop up. Select "Mapper"
1. You will be instructed to drive to p1. You need to click ok.
1. A window will pop up that says Keyboard Drive / ADM. Click that title bar to get the focus in the pop up.
1. Use the arrow keys to get close to p1. You can hold down the Ctrl key and use the arrows for finer steps. 
1. When you are quite close to p1, hit F7, which will let the laser tracker lock onto the reflect using a spiral search.
1. The Red indicator in the Instrument Docking Bar on the right panel should turn green and display the letters "ADM", which means it has locked onto the reflector. If this doesn't lock on and display ADM, repeat step 13 (hit F7).
1. Close the Keyboard Drive / ADM box by clicking the x in the upper right
1. You are now ready to trigger, either via the alligator clips (dry short) option on the cart (green plug in back of interface module), or via MIDAS DAQ (white cable from relay going to back of interface module)

![API T2 Back Panel (Log in to Elog to see)](https://muon.npl.washington.edu/elog/g2/General+Field+Team/151007_122506/API_T2_back_panel.jpg?lb=General+Field+Team)
API_T2_back_panel.jpg

### Recovery

Sometimes the beam will be lost. Hit Continue and see if it resumes measurements. If not, provide another trigger

