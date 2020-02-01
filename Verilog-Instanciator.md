# Verilog Instanciator

I've always thought it was a pain to instanciate a submodule within another verilog module: you have to indicate every single port name from the submodule, indicate which wire you will connect it to... And what about the naming of all those wires? Do you name them from the point of view of the outter module or from the point of view of the submodules, or you pick whatever existing wire you already have defined in the outter module?

I personally couldn't find any systematic method regarding how to handle this in a mechanical way. So I came up with my own way!

## The principles behind it

For every module M we will instanciate, we will declare new wires for all input ports of M, 


I put it in practice, manually, while connecting all the modules in my HRM CPU microprocessor design. And it helped me a lot!

Then I though I could automate it! Which I did!