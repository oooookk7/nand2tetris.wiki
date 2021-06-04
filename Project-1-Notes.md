## [Project 1](https://www.nand2tetris.org/project01): Boolean Logic

Focuses on the basic boolean logic gates that are the fundamental building blocks that builds a computer. It is made up of transistors known as the [MOSFET (Metal–Oxide–Semiconductor Field-Effect Transistor)](https://en.wikipedia.org/wiki/MOSFET).

The `Nand` would be a primitive gate and gates such as `And`, `And16`, `DMux`, `DMux4Way`, `DMux8Way`, `Mux`, `Mux16`, `Mux4Way16`, `Mux8Way16`, `Not`, `Not16`, `Or`, `Or16`, `Or8Way` and `Xor` would be implemented in this project using HDL (Hardware Description Language).

### How to navigate the project:

1. The boolean table for each logic chip can be found in the related `.cmp` files.
2. The hardware description language (HDL) can be found in the related `.hdl` files.
3. The test scripts are found in the `.tst` files. To run them, run the `./HardwareSimulator.sh` file, click on "Load Script" and select the related `.tst` file.

The primitive chips can be found in the tutorial for "Hardware Simulator" in [here](https://www.nand2tetris.org/software).

### How does the [MOSFET](https://en.wikipedia.org/wiki/MOSFET) transistor works?

<img src="https://lh3.googleusercontent.com/proxy/psU23BjRfr_s72B2i4QfyQkG5GVO74nyIDHr7r7__vye_DL0EP6gHOuCSnqnsVG47sObUZ0reHIJPntQQrwgyntgJ2rfbX59oIhmHKB3Ad11LQ" width="350" height="auto"/>

(Source: [Harvey Mudd College, n.d.](http://fourier.eng.hmc.edu/e84/lectures/ch4/node13.html))

The MOSFET is made up of silicon and consists of the source, drain and gate terminals.

There are 2 types of MOSFET - the pMOSFET and nMOSFET. In the nMOSFET, the source and drain are n-type and well p-type, and its the opposite for pMOSFET. The n/p-types are created from a process called doping, which introduces a foreign substance to modulate its electrical properties. In this example, we will use the nMOSFET.

The n-type usually introduces another element such as phosphorus (which consists of 5 valence electrons) as it fits with silicon with an extra electron to move around. And as for p-type, it introduces another element such as boron (which consists of 3 valence electrons) as it creates a "hole" for the extra electron to fit in.

<img src="https://cdn.britannica.com/40/76440-004-4997EDA7/CMOS-metal-oxide-semiconductor-pair-semiconductors-voltage-fashion.jpg" width="450" height="auto"/>

(Source: [Britannica, n.d.](https://www.britannica.com/technology/complementary-metal-oxide-semiconductor) - _See the top-left in default state and bottom-left when voltage is applied_)

This is the default state when no voltage is applied to the gate, since the n-type electron would fit into the p-type "hole" to create the depletion layer in-between the source/drain and the well, where the layer is negative hence effectively creates a barrier against the rest of the moving electrons from the source/drain to the well. This would represent the `0` state.

When positive voltage is applied to the gate, it attracts the electrons from the n-type to the p-type and overcomes the repulsion from the depletion layer (and hence shrinking it). Electric current would flow from source to sink, thus making the `1` state. _Point to recap is that particles becomes negatively charged when it gains electrons, and positively charged when it lacks electrons._

<img src="https://r2.community.samsung.com/t5/image/serverpage/image-id/933151iF107CE9663CFCA6D?v=1.0" width="350" height="auto" />

(Source: [@ddrs, 2020](https://r2.community.samsung.com/t5/Tech-Talk/Flash-memory/td-p/4457583))

In the case of a flash memory cell (e.g. used for flash storage), it uses a [Floating-gate MOSFET](https://en.wikipedia.org/wiki/Floating-gate_MOSFET), where it contains two gates instead of one, where the top gate is called the CG (Control Gate) and the bottom is FG (Floating Gate). Because the FG is insulated by a sourrounding oxide, the electrons in the FG are trapped and will retain in there for years.

Turning on the voltage on the CG would cause the electrons to be pulled up to the floating gate, and when there are electrons trapped, the electrons cannot pass through the well due to the efficacy of a barrier similar to the depletion layer, hence interpreted as `0`. When there is none, electrons can pass through the well and hence interpreted as `1`. 

<img src="https://www.researchgate.net/profile/Jagan-Meena/publication/265727614/figure/fig8/AS:201522748104719@1425058175786/Comparison-of-NOR-Flash-array-and-NAND-Flash-array-architectures.png" width="200" height="auto" />

(Source: [Jagan Meena et., 2014](https://www.researchgate.net/publication/265727614_Overview_of_Emerging_Non-volatile_Memory_Technologies))

The common types are the NAND and NOR gate flash memory cells. Generally, NAND cells are much prefer due to the NOR larger cell size resulting in a higher cost per bit and slower write and erase speeds. However, NOR cell are more reliable and rarely go through an issue like bit-flipping where some bits gets reversed, causing NAND flashes to be shipped with bad blocks scattered randomly through, having to manage bad block handling, as they are shipped with zero bad blocks with low bad block accumulation during its lifespan. In terms of power, NOR flash may typically require more current than NAND flash in the initial power on, but its standby current is much lower than NAND flash. Both instantaneous active power is comparable for both.

These cells are then stacked according to its gate type to form multi-bit level cells, forming a SSD (or a flash memory).