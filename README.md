# 4-bit-binary-divider
## Reg No: 212226370006
## Name: SUBASHRI M
## EXPT. NO. :6 DESIGN A 4-BIT BINARY DIVIDER USING VERILOG
## Aim:
To design, implement, and simulate a 4-bit binary divider using Verilog
HDL and verify the design's functionality through simulation in Xilinx Vivado.
## Requirement:
1. System Verilog-supported software (ModelSim or Xilinx Vivado)
2. Computer system with a supported operating system (Windows/Linux/Mac)

## Verilog Code:
a. Divider Design (divider.v)
```
module_divider
( input [3:0] dividend, // 4-bit Dividend
input [3:0] divisor, // 4-bit Divisor output
reg [3:0] quotient, // 4-bit Quotient
 output reg [3:0] remainder // 4-bit Remainder
);
 integer i;
 always @(*) begin
 quotient = 4'b0; // Initialize quotient to 0
 remainder = 4'b0; // Initialize remainder to 0

 for (i = 3; i >= 0; i = i - 1) begin remainder = remainder
<< 1; // Left shift the remainder remainder[0] = dividend[i]; //
Bring down next bit of dividend

 if (remainder >= divisor) begin remainder = remainder -
divisor; // Subtract divisor from remainder quotient[i] = 1; // Set
quotient bit to 1 end end
 end
endmodule
```
b. Testbench (divider_tb.v)
```
module divider_tb; reg [3:0]
dividend, divisor; wire [3:0]
quotient, remainder; //
Instantiate the Divider Module
 divider uut (
 .dividend(dividend),
 .divisor(divisor),
 .quotient(quotient),
 .remainder(remainder)
 );
 initial begin // Apply Test Cases dividend =
4'b1010; divisor = 4'b0011; // 10 / 3 #10 dividend =
4'b1100; divisor = 4'b0100; // 12 / 4
 #10 dividend = 4'b1111; divisor = 4'b0110; // 15 / 6
 #10 dividend = 4'b0111; divisor = 4'b0010; // 7 / 2
 #10 dividend = 4'b1001; divisor = 4'b0101; // 9 / 5
 #10 $stop;
end
 initial begin
 $monitor("Time=%0t | Dividend=%b | Divisor=%b | Quotient=%b |
Remainder=%b",
 $time, dividend, divisor, quotient, remainder);
end
endmodule
```
## Procedure:
1. Create a New Project:
• Open Xilinx Vivado and click Create New Project.
• Select RTL Project and name the project (e.g., Divider_Project).
• Choose the appropriate FPGA board and settings.
2. Add Source Files:
• Add divider.v as the design source.
• Add divider_tb.v as the simulation source.
3. Synthesis and Implementation:
• Click on Run Synthesis to ensure there are no syntax errors.
• Proceed to Implementation and resolve any warnings if needed.
4. Simulation:
• In the Flow Navigator, click Run Simulation > Run Behavioral Simulation.
• Right-click in the waveform window and select Add All Signals to
Waveform.
• Adjust the simulation time and observe the output in the waveform window.
5. View and Export Waveform:
• Use the Zoom and Fit to Screen options to clearly view the waveform.
• Export the waveform by selecting File > Export > Waveform and save it as
.png or .pdf.
Output:
<img width="1600" height="820" alt="image" src="https://github.com/user-attachments/assets/7430a3d0-e67c-4e6b-9bc8-60d04064ac3b" />


## Conclusion:
• A 4-bit binary divider was successfully designed and simulated using
Verilog HDL.
• The simulation verified the design’s correctness, producing accurate
quotient and remainder values.
• The design can be extended to higher bit-widths for more complex division
operations. 
