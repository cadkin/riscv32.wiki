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
![ONENOTE_UiWZP2xuIn](https://user-images.githubusercontent.com/42788478/157791158-68af45ed-5158-4c93-b7c5-4ea50fc789dc.png)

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
Stall pipeline until forwardable like in Branch Hazard 2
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
Stall pipeline until forwardable like in Branch Hazard 3
## Diagram
![ONENOTE_GUce1dmiTM](https://user-images.githubusercontent.com/42788478/157791852-58aa609e-5e82-484b-9a20-f6eea57d1588.png)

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
![ONENOTE_jXWYVei6xB](https://user-images.githubusercontent.com/42788478/157791930-f0d326bc-369e-4b13-8ce1-1fcbae47b7ce.png)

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
Forward MEM to EX. (NOTE: Can also handle Store Hazards)
## Diagram
![ONENOTE_XZDsAam6ct](https://user-images.githubusercontent.com/42788478/157791987-7b959f14-ad61-4b7c-a49c-17621b0f4acc.png)

# Data Hazard 3
## Signals Involved
### forwarding.sv
* cond1_3
* cond2_3
## Solution
Forward WB to EX. (NOTE: Can also handle Store Hazards)
## Diagram
![ONENOTE_LHQBdAkG8P](https://user-images.githubusercontent.com/42788478/157792019-a3b29d10-f496-4635-b34e-021e6d7eed78.png)

# Store Hazard
## Signals Involved
### memory.sv
* ctrl_fwd
* memforward
## Solution
Forward MEM to MEM.
## Diagram
![ONENOTE_yv1s09j1fI](https://user-images.githubusercontent.com/42788478/157795670-c3723359-a8cd-4351-b8f7-e15904e4b400.png)

