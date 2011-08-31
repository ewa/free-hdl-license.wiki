# Rights #

What rights should a Free HDL license confer?  I see two main (related) reasons why this might be different from normal Free Software:

1.  For a most software, the intended "consumer" of the code is the end user.  I suspect this is almost never true of HDL "cores."  Rather, most of these are meant to be used by other designers.  

2.  Installing, removing, and modifying software is generally easy unless someone is actively trying to prevent it.  This is not at all true of HDL designs:  If the design is used to make an ASIC which is surface-mount soldered onto a circuit board, that's not modifiable for most practical purposes.  FGPAs are re-programmable, but it's a serious undertaking.

## Implications ##

1.  The *end user*'s freedom is an important value in the Free Software community.  If we consider that important, we may need to place a comparatively higher burden on the designer who wishes to use a free core.  Is it OK to fix a free core in an ASIC?  If a free core is used in an FPGA design, do we require the hardware in which it is used to support re-programming? 