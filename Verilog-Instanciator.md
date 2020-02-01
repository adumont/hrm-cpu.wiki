# Verilog Instanciator

I've always thought it was a pain to instanciate a submodule within another verilog module: you have to indicate every single port name from the submodule, indicate which wire you will connect it to... And what about the naming of all those wires? Do you name them from the point of view of the outter module or from the point of view of the submodules, or you pick whatever existing wire you already have defined in the outter module?

I personally couldn't find any systematic method regarding how to handle this in a mechanical way. So I came up with my own way!

## The principles behind it

For every module M we will instanciate, we will declare new wires for all ports of M. The name of these wires will follow these rules:
- Input/Output wires will have their names prefixed with i_/o_,
- Followed by the name of the instance of the module,
- Followed by the port name

For example, let's consider a module which declaration would look like this:

```
module ALU (
        input  wire        [2:0] aluCtl,
        input  wire signed [7:0] inR,
        input  wire signed [7:0] inM,
        output reg  signed [7:0] aluOut,
        output reg               flag
    );
    [...]
endmodule
```

We'd like to instanciate it once in a new top module. Let's call `alu0` this new instance of ALU. 

First, we'll start by declaring new wires:

```
wire        [2:0] i_alu0_aluCtl;
wire signed [7:0] i_alu0_inR;
wire signed [7:0] i_alu0_inM;
wire signed [7:0] o_alu0_aluOut;
wire              o_alu0_flag;
```

I put it in practice, manually, while connecting all the modules in my HRM CPU microprocessor design. And it helped me a lot!

Then I though I could automate it! Which I did!