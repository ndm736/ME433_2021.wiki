**Not ready yet**

Once you have designed and tested a circuit in a breadboard you should transfer it to a permanent, soldered solution to prevent wires from falling out. A PCB, or printed circuit board, is designed in software and ordered from a "board house". Depending on complexity, PCBs can be made for a few tens of dollars and delivered within a week (shipping is most of the cost!). I will order enough of the PCBs that I have designed so that you can use mine, but if you want you can order the PCB that you will design for your own, custom board.  

I will order from [PCBway](https://www.pcbway.com/), other common board houses are [OSHPARK](https://oshpark.com/), [JLCPCB](https://jlcpcb.com/), and [SeeedStudio](https://www.seeedstudio.com/fusion_pcb.html) (I have a sneaking suspicion that all of them are manufactured in the same factory). There are also some manufacturers closer to Chicago, like [Twisted Traces](https://www.twistedtraces.com/) over by O'Hare and [Advanced Circuits](https://www.4pcb.com/) in Colorado, but they tend to be more expensive.  

A PCB is designed in several steps in a 2d CAD software. We will use the free version of [Eagle](https://www.autodesk.com/products/eagle/overview). Industry tends to use [Cadence](https://www.cadence.com/en_US/home/tools/pcb-design-and-analysis.html), and the open source [Kicad](https://kicad.org/) is good too.  

The steps are:
1. Collect datasheets for all the components and make a library of parts
2. Draw the circuit diagram (netlist)
3. Draw the layout (the actual wires)
4. Generate the files (Gerber files) and send to the board house



