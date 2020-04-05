
Troubleshooting Common Problems
===============================

Complex systems can fail in prolific ways. This page serves as a collection of common problems and how to solve them. Alternatively search our [mailing list](https:) archive and also do not hessitate to post yourself.


Cutting Precision and Sporadic Offsets
--------------------------------------
The following deals with some common problems regarding cutting accuracy. Accuracy issues below 1mm are very often related to adjustment shortcomings at the belts, rollers, and/or optics. Accuracy issues above 1mm are evidence for deeper mechanical or electrical problems. For details see [Stepper Motors Losing Steps](#stepper-motors-losing-steps). 

#### Low Belt Tension
This is probably the number one cause for small offsets (sub-mm). Due to a loose belt the cart has some wiggle room. Cuts in opposite direction will be offset to whatever range the loose belt allows. To fix, make sure to increase the belt tension by repositioning the idler. Loosen the idler screw, push the idler screw outwards at its base with the help of a thin screw driver (which you slide in between extrusion and ball bearing), tighten firmly in new position.

#### Belt/Y-Cart Alignment
The y-cart has two belts which assure the perpendicularity of this cart. The lack of alignment rotates the cart along its vertical center axis. Always make sure this cart is perpendicular to the rails. Especially adjusting y-belt tension can cause misalignment. To adjust, loosen one shaft coupling's set screw, push the y-cart all way back gainst its end stops, and retighten the set screw.


Stepper Motors Losing Steps
---------------------------
Losing steps is a fairly common issue with stepper motor systems. It is caused by either the gantry having too much resistance (rail or belt) or the stepper too little torque. You fix it by making sure the gantry is aligned and clean and the motors are functioning properly.

#### Rail Resistance
Generally speaking the gantry is fine if there is no noticable misalignment and/or visible dirt build-up on the rails. Technically one of the ball bearing rollers can also fail but this is unusual. Test the carts with the stepper belt disconnected because the motors self-induce and cause friciton that oddly feels like a rail problem. Align all the rollers so they grab the rail nicely. Tilt the cart in all directions and make sure this still holds true. Every roller should be in contact but not so hard that you cannot manually rotate it any more. Also when you manually rotate them (while in light contact with the rail) they should all have about the same resistance. This gives you a sense how hard they press against the rail. If a roller presses onto the rail too hard you are just unecessarily wearing down your rail.

#### Belt Resistance
The v14.03 system is quite tolerant about belt tension. Still the belts can be over-tensioned. Basically when the tension reaches levels that causes shafts, idlers, and pulleys to bend you may introduce unecesary friction into the system.
