To build the project, first run CMake to configure makefile:  

```
cmake -S /home/ktopolov/MachineLearningModels -B /home/ktopolov/MachineLearningModels/install
cmake -S /home/ktopolov/MachineLearningModels -B /home/ktopolov/MachineLearningModels/install -DCMAKE_BUILD_TYPE=Debug
```

The top one configures for normal build and the bottom for debug. I have aliases `cmake_it` and `cmake_it_debug` defined in my `~/.bashrc` respectively.

To build the project, run `make`:
```
make -C /home/ktopolov/MachineLearningModels/install
```
I have the alias `build_it` defined for this.

To run an executable, you'll need to find it under the `install/` folder. Running the file can be done by simply typing the name of the executable:
```
install/test_matrix_multiply
```

Debugging with GDB can be done (only if using `cmake_it_debug`) as:
```
gdb --args install/test_matrix_multiply <OtherCLIArgs>
```