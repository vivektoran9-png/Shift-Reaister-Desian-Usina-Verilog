# Shift-Reaister-Desian-Usina-Verilog


module universal_shift_reg(
    input clk,
    input rst,
    input [1:0] mode,    // 00: Hold, 01: Shift Right, 10: Shift Left, 11: Parallel Load
    input [3:0] d_in,    // Parallel Input
    input si_left,       // Serial input for shift left
    input si_right,      // Serial input for shift right
    output reg [3:0] q   // Parallel Output
);

    always @(posedge clk or posedge rst) begin
        if (rst)
            q <= 4'b0000;
        else begin
            case (mode)
                2'b01: q <= {si_right, q[3:1]}; // Shift Right (SIPO/SISO)
                2'b10: q <= {q[2:0], si_left};  // Shift Left (SIPO/SISO)
                2'b11: q <= d_in;               // Parallel Load (PISO)
                default: q <= q;                // Hold
            endcase
        end
    end
endmodule
