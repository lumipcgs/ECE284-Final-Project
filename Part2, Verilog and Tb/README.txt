ECE284 Final Project - Verilog (Part 1 Step 2-4, Part 2)

part1/  8x8 core for the squeezed layer (features[27], 8 -> 8, 4x4 feature map)
  python3 gen_data.py --x x_int.npy --w w_int.npy      (without --x: random x_int)
  iverilog -c filelist -o compiled && vvp compiled      -> "No error detected"

part2/  differential frame processing, input X0-X3 in input_batch/
  python3 gen_diff.py --frames input_batch/X0.txt input_batch/X1.txt input_batch/X2.txt input_batch/X3.txt --w w_int.npy
  iverilog -c filelist -o compiled && vvp compiled                              (differential, about 6 min)
  iverilog -DCONVENTIONAL -c filelist -o compiled_conv && vvp compiled_conv     (conventional, about 9 min)
  add -DDUMP to dump the waveform

w_int.npy: integer weights of features[27] from the team checkpoint (92.56%).
The inst bit map is listed at the top of verilog/core.v in each part.
