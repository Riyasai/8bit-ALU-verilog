DESIGN CODE
`timescale 1ns / 1ps
//////////////////////////////////////////////////////////////////////////////////
// Company:
// Engineer:
//
// Create Date: 28.05.2025 09:05:04
// Design Name:
// Module Name: alu_6bit
// Project Name:
// Target Devices:
// Tool Versions:
// Description:
//
// Dependencies:
//
// Revision:
// Revision 0.01 - File Created
// Additional Comments:
//
//////////////////////////////////////////////////////////////////////////////////
module alu_8bit (A, B, opcode, result);
input [7:0] A;              // 8-bit input A
input [7:0] B;              // 8-bit input B
input [3:0] opcode;         // 4-bit opcode (16 possible values)
output reg [7:0] result;    // 8-bit output result

always @(*)
begin
case (opcode)

4'b0000: result = A + B;                                                                 // Addition
4'b0001: result = A - B;                                                                // Subtraction
4'b0010: result = A & B;                                                               // AND
4'b0011: result = A | B;                                                              // OR
4'b0100: result = A ^ B;                                                             // XOR
4'b0101: result = ~A;                                                               // NOT A
4'b0110: result = A << 1;                                                          // Left Shift A by 1
4'b0111: result = A >> 1;                                                         // Right Shift A by 1
4'b1000: result = (B == 0) ? 8'b00000000 : A / B;                                // Division with zero check
4'b1001: result = (B == 0) ? 8'b00000000 : A % B;                               // Modulo with zero check
4'b1010: result = (A == B) ? 8'b00000001 : 8'b00000000;                        // A == B
4'b1011: result = (A > B) ? 8'b00000001 : 8'b00000000;                        // A > B
4'b1100: result = (A < B) ? 8'b00000001 : 8'b00000000;                       // A < B
4'b1101: result = A - 1;                                                    // Decrement A
4'b1110: result = A + 1;                                                   // Increment A
default: result = 8'b00000000;                                            // Default value (safety)
endcase
end
endmodule
