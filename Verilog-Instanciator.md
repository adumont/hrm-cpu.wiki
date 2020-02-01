# Verilog Instanciator

I've always thought it was a pain to instanciate a submodule in a verilog module: you have to indicate every single port name from the submodule, connect them to a wire,... And what about the naming of wires? Do you name them from the point of view of the outter module or from the point of view of the submodule, or you pick whatever existing wire you already have define in the outter module? Well, I personally couldn't find any systematic method regarding how to handle this in a mechanical way. So I came up with my own method!

## The principles behind it



I put it in practice, manually, while connecting all the modules in my HRM CPU microprocessor design. And it helped me a lot!

Then I though I could automate it! Which I did!