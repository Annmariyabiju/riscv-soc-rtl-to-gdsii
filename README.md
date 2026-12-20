# RISC-V SoC — RTL-to-GDSII Physical Design (OpenROAD & Sky130)

End-to-end ASIC physical design implementation of a `riscv_soc` design using **OpenROAD-flow-scripts** with the open-source **SkyWater Sky130 (`sky130hd`)** PDK.

## Physical Design Flow Completed
1. **RTL Synthesis** (Yosys)
2. **Floorplanning & Power Distribution Network (PDN)**
3. **Placement** (Global & Detailed)
4. **Clock Tree Synthesis (CTS)**
5. **Routing** (Global & Detailed)
6. **Final GDSII Generation & Layout Inspection** (OpenROAD & KLayout)

## Final GDSII Layout (KLayout)
![RISC-V SoC Final GDSII Layout](RISC-V_Final_Layout.png)

## Tools Used
- **EDA Flow:** OpenROAD (`openroad/orfs:latest`), Yosys
- **PDK:** SkyWater Sky130 (`sky130hd`)
- **Layout Viewer:** KLayout
