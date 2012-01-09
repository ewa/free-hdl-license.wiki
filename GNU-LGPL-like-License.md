GNU LGPL-like HDL License
============================

**Draft 0.1 Not for actual use yet! Just some ideas!**

This license incorporates the Free Software Foundation (FSF) Lesser General
Public License version 3 (LGPL3), which can be found for the moment at
http://www.gnu.org/licenses/lgpl.html

You are granted a license to the covered work under the terms of the
LGPL3 license, except for the following changes:

## Text from [[GPL-like license]], copied verbatim

* The covered work ("software" or "program" in the GPL) may include
  human- or machine-readable specifications which describe the
  structure, function, or other properties of a computational,
  electronic, or electromechanical system.  These specifications ("the
  design") may be executable as software on a general-purpose
  computer, or may translatable to such a form, but other uses are
  both permitted and governed by this license.  The terms "design",
  "software", and "program", occurring anywhere in this text or the
  GPL may refer to any such work.

* The following activities are considered forms of "running" the
  covered work, and any rights or obligations associated with running
  a program in the GPL shall apply.  In all cases, transferring,
  leasing, lending, or in any other way making available to others an
  artifact which contains, implements, or embodies the design shall be
  considered propagating or conveying the design, and not merely
  running it.

  * Running a computer program which implements or simulates the
  behavior described by the design.
    
  * Loading an object code form of the un-modified design into a
  programmable-logic device, so long as the device is used only by
  you.
  
  * Creating and using a physical artifact which realizes the
  un-modified design, so long as the artifact is used only by you.

<!-- * If the normal process of generating runnable object code from source -->
<!--   code for this design includes the generation of intermediate forms -->
<!--   of source code, and no human modification of those intermediate -->
<!--   forms is required, those forms are _not_ required to be included in -->
<!--   the Corresponding Source of the object code. -->

* The covered work _may_ be combined with other differently licensed
  work into a single object code file and considered an "aggregate" as
  described in Section 5 if and only if the works are truly
  independent, as determined by the following conditions:

  1. The user has both the rights and practical means to modify the
  covered, without losing the functionality of the
  differently-licensed work or the system as a whole, as described
  under "Installation instructions."

  2. The covered work does not depend on the differently-licensed work
  for its operation.

  3. The user has both the rights and practical means to remove the
  differently-licensed work without losing the functionality of the
  covered work.

* Under "Additional Terms" (Section 7), you may _additionally_
  supplement this license with terms:
  * Requiring that any user product containing or embodying the
  covered work _must_ be user-modifiable.


## LGPL-Specific Material

* We will use the term "incorporating design" synonymously with
  "application," as defined in LGPL3 Section 0.
 
* The following are considered "making use of an interface provided by
  the library". 

  * Instantiating modules defined by the library in a larger design
  * Calling functions or tasks defined by the library
  * Incorporating the library's tests, assertions, or other
  verification statements into those of the incorporating design, so
  long as they used specifically to verify the library itself or the
  incorporating design's use of the library.
  
* If the incorporating design makes use of an interface provided by
  the library but is not otherwise based on the library, any automated
  or manual mechanism for combining code from the library with code
  from the application may legitimately be considered "linking."  For
  example, synthesizing a combined work directly from a mixture of
  application and library source files is acceptable.
