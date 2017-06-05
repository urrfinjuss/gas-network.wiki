
***
The configuration of the gas network is given in a file, that lists the network nodes, pipes and 
compressors, here is the demo example:

    4        4        2
    0      0.0  -0.6550	        1
    1      0.0  -0.0421	        0
    2      0.5   0.6400	        0
    3     -0.5   0.9600	        0
    0        0        1	   0.9144	50
    1        1        2	   0.9144	80
    2        1        3	   0.9144	80
    3        2        3	   0.6350	80
    0        0        0
    1        1        1

The first line gives the total number of nodes, pipes and compressors in the network:

    4        4        2

The demo example contains 4 nodes, 4 pipes and 2 compressors. Now that the numbers of 
elements have been specified, their properties need to be established. The lines 2 through 5
of the demo example list the node properties: 

    0    0.0  -0.6550	1
    1    0.0  -0.0421	0
    2    0.5   0.6400	0
    3   -0.5   0.9600	0

The column #1 is the node number, the columns #2 and #3 give the node (x,y) coordinates in the 
GUI tool (they are optional, and have no effect on simulation), the final column describes the type 
of the node w.r.t to the type of boundary conditions (BCs) that are enforced and can be: 
* 0 - specified demand (flux)
* 1 - specified pressure

The following four rows #6 to #9 to list the pipes of the network:

    0	     0	      1	   0.9144	50
    1	     1	      2	   0.9144	80
    2	     1	      3	   0.9144	80
    3	     2 	      3	   0.6350	80

The column #1 is the pipe number, the columns #2 and #3 list the origin node and the destination 
node respectively, and columns #4 and #5 give the pipe diameter (m) and the pipe length (km).

The last section of the configuration (rows #10 - #11) file lists the details of compressor units:

    0  0  0
    1  1  1

The first column is the number of compressor, the column #2 gives the node number at which the compressor 
is located, and the column #3 gives the number of gas pipe towards which the pressure is amplified.