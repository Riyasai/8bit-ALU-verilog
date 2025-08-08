
TEST BENCH CODE

module alu_tb;
reg [7:0] A, B;             // 8-bit inputs
reg [3:0] opcode;           // 4-bit operation selector
wire [7:0] result;          // 8-bit output from ALU

 // Instantiate 
alu_8bit uut (
.A(A),
.B(B),
.opcode(opcode),
.result(result)
 );

initial begin
// Print header
$display("Time\tA\t\tB\t\topcode\tresult");
$monitor("%0t\t%b\t%b\t%b\t%b", $time, A, B, opcode, result);

// Set initial inputs
A = 8'b00000101;  // 5
B = 8'b00000011;  // 3

// Test all 16 operations
opcode = 4'b0000; #10;  // ADD
opcode = 4'b0001; #10;  // SUB
opcode = 4'b0010; #10;  // AND
opcode = 4'b0011; #10;  // OR
opcode = 4'b0100; #10;  // XOR
opcode = 4'b0101; #10;  // NOT A
opcode = 4'b0110; #10;  // A << 1
opcode = 4'b0111; #10;  // A >> 1
opcode = 4'b1000; #10;  // A / B
opcode = 4'b1001; #10;  // A % B
opcode = 4'b1010; #10;  // A == B
opcode = 4'b1011; #10;  // A > B
opcode = 4'b1100; #10;  // A < B
opcode = 4'b1101; #10;  // A - 1
opcode = 4'b1110; #10;  // A + 1
opcode = 4'b1111; #10;  // Default (unused)

$finish;
end

endmodule


