I wasn't planning to support HAM, but some idle thoughts on the train this morning made me realise it might be quite easy to support.

Currently I use a single 6 plane planar2Chunky() function to generate all display data. My plan is to split it into two functions. One 4 plane function for Hires modes (this will be computationally cheaper, which is good since it is called twice as often as the lores function), and one 6 plane function for lores and HAM.

The loresP2C... 
No HAM flag... run as normal.
If the HAM flag is set, then the first 16 colours, treat as normal. I the control bits are set, then copy the value from the previous pixel and apply the modification to which ever colour is selected. Write pixel value to frame buffer.
