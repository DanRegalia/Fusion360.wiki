Welcome to the Fusion360 JTech laser Post processor wiki!

There are 2 versions of the post processor.  
They both work by setting the spindle speed to the strength you want. 
The scale is 0-10000
1000 = 10%
2000 = 20%
etc.

jTech_laser_grbl9.cps - Works with GRBL .9

jTech_laser_grbl11.cps - Works with GRBL 1.1

For the GRBL 1.1, you just have to set your min and max values in the post processor section under grbl30value and grbl31value.  You can see these values by hitting $$ in your controller settings.  

I would suggest you putting these in your private post processor library to keep them from disappearing.

To get started with the tools, go ahead and import the tool library also posted in here as a tool library. 




