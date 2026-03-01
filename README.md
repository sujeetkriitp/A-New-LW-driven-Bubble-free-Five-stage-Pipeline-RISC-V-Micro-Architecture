# A-New-LW-driven-Bubble-free-Five-stage-Pipeline-RISC-V-Micro-Architecture
In order to mitigate the LW-induced stall and bubble, a novel micro- architecture of five-stage pipelined RV32I processor has been proposed. The core is implemented utilizing 32-bit RISC-V ISA [64] base extension ’I’ to make it energy- efficient. It just includes the 36 RV32I ISA instructions that are essential. 
The five-stage pipelined RISC-V processor core is designed and implemented having
the support of 36 RISC-V ISA instructions. The LW hazard is the only data hazard
that is not resolved by bypassing and needs to stall, which introduces a bubble at the
output. Due to this special type of data hazard, pipeline architecture has to sacrifice one
clock cycle. This causes a bubble to be generated at the execution stage, which then
propagates through the pipeline stages at the output.
A unique test program has been
built to demonstrate all the forms of data hazards described in the Table
<img width="1330" height="765" alt="image" src="https://github.com/user-attachments/assets/6e7d4ad8-fa8a-43b9-856e-2ca20f6eaa8f" />
Data hazard illustration for the test program
<img width="1335" height="744" alt="image" src="https://github.com/user-attachments/assets/6bfae7b8-63f8-4a35-bb0e-37a85287f2aa" />
<img width="1328" height="741" alt="image" src="https://github.com/user-attachments/assets/f4ceb46f-8e49-4ef2-b757-856feb83ed5f" />
Lw hazard handling in 5-stage RV32I processor core with Data hazard unit: Simulation Result
<img width="1338" height="745" alt="image" src="https://github.com/user-attachments/assets/d7ee22a4-4be6-4866-9340-0ba058083225" />

Proposed Bubble Mitigation Algorithm

<img width="1326" height="747" alt="image" src="https://github.com/user-attachments/assets/49ffd838-5b08-4fbe-88e4-3d3efbde99d6" />

Micro architecture for address generation
<img width="1337" height="748" alt="image" src="https://github.com/user-attachments/assets/2562f0c8-c135-409a-b92b-38de655a0de8" />

Proposed lw-driven bubble-free five-stage pipelined RISC-V processor core
<img width="1332" height="755" alt="image" src="https://github.com/user-attachments/assets/cbcab4d6-3a0c-4f8d-b5b6-2751d130547e" />

LW-driven Bubble-free Five-stage Pipeline RISC-V Micro-Architecture: RTL Simulation
<img width="1343" height="752" alt="image" src="https://github.com/user-attachments/assets/faa3142c-d372-4367-8883-a7da2b81b915" />

<img width="1335" height="755" alt="image" src="https://github.com/user-attachments/assets/745078bb-770b-40ec-a0bd-6593f4b37fe0" />
<img width="1336" height="746" alt="image" src="https://github.com/user-attachments/assets/6a2f7bf4-0002-4652-bbdd-b2ad05b1c72e" />
<img width="1344" height="749" alt="image" src="https://github.com/user-attachments/assets/ba4885ec-5fdb-4a8b-b72d-73884bf36352" />
<img width="1334" height="757" alt="image" src="https://github.com/user-attachments/assets/8331204f-376d-49e2-81b8-8b458c35f735" />
<img width="1338" height="756" alt="image" src="https://github.com/user-attachments/assets/e6b1bc19-8af6-4911-bb30-29829945750a" />
Publication Link :- https://ieeexplore.ieee.org/abstract/document/11240208
