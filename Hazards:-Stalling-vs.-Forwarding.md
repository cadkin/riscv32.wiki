This page lists pipeline hazard scenarios and how the core handles them, either with stalling or forwarding.
## Arrow Color Meanings
* Blue - Pipeline registers match
* Red - Normal flow of data without forwarding
* Green - Path of forwarded data

# Load Hazard
## Signals Involved
### compare.sv
* zero1
* zero2
### hazard.sv
* hzi1
* hzi2
## Solution
Stall pipeline.
## Diagram
![ONENOTE_72vbEoxl5u](https://user-images.githubusercontent.com/42788478/157359963-1a8bb1b0-8922-4de2-9839-9f7935b06e0e.png)

# Branch Hazard 1
## Signals Involved
### compare.sv
* zero1
* zero2
### hazard.sv
* hzi1
* hzi3
* hzi6
* hzi7
## Solution
Stall pipeline.
## Diagram
![ONENOTE_abWgvPNXSm](https://user-images.githubusercontent.com/42788478/157359988-92eb10b4-1cef-40f4-a9c7-5e4cf07045fc.png)

# Load/Branch Hazard
## Signals Involved
### compare.sv
* zero3
* zero4
### hazard.sv
* hzi4
* hzi5
* hzi6
* hzi7
## Solution
Stall pipeline.
## Diagram
![ONENOTE_fUsbWhQkc4](https://user-images.githubusercontent.com/42788478/157360022-278f563c-88e5-4b8e-a95d-794e04b5a513.png)

# Branch Hazard 2
## Signals Involved
### compare.sv
* zero3
* zero4
### branch_forward.sv
* sel1
* sel2
## Solution
Forward EX to ID (branch decision module).
## Diagram
![ONENOTE_8TWworJtcd](https://user-images.githubusercontent.com/42788478/157360037-1f9a47d7-263e-452a-a149-eae89e0816b1.png)

# Branch Hazard 3
## Signals Involved
### compare.sv
* zeroa
* zerob
### branch_forward.sv
* sel1
* sel2
## Solution
Forward MEM to ID (branch decision module).
## Diagram
![ONENOTE_I0lofBGYES](https://user-images.githubusercontent.com/42788478/157360057-53154b02-6188-42c0-895f-7e0f7e01384e.png)

# Data Hazard 1
## Signals Involved
### forwarding.sv
* cond1_1
* cond2_1
## Solution
Forward EX to EX.
## Diagram
![ONENOTE_pIBb17Njuz](https://user-images.githubusercontent.com/42788478/157360075-329cbeae-d2aa-4819-98a5-c0854ade03c3.png)

# Data Hazard 2
## Signals Involved
### forwarding.sv
* cond1_2
* cond2_2
## Solution
Forward MEM to EX.
## Diagram
![ONENOTE_vP5CujmUQu](https://user-images.githubusercontent.com/42788478/157360084-d5931106-5a82-4e0f-be03-0f0946884ac6.png)

# Data Hazard 3
## Signals Involved
### forwarding.sv
* cond1_3
* cond2_3
## Solution
Forward WB to EX.
## Diagram
![ONENOTE_hEN2HF18oR](https://user-images.githubusercontent.com/42788478/157360091-9d7a538f-0397-43d7-bf7c-08a88356cd23.png)
