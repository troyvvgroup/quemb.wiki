### Mac Installation of QuEmb:

In the newer versions of QuEmb, we use C++ to speed up integral transformations and greatly expand the system size limits for BE. This does require compilation, however.

When installing QuEmb on a Mac, you may run into issues because of the requirements of a C++ compiler and `OpenMP`. Even when correctly recursively cloning the code with all of the submodules, pip installing QuEmb may raise an error like: 

``Could NOT find OpenMP_CXX``

The disagreement between Apple's default clang++ compiler and OpenMP is apparently common. There are likely multiple ways to get around it. I (Leah) have installed clang with `llvm`, as suggested by this page on [stack overflow](https://stackoverflow.com/questions/43555410/enable-openmp-support-in-clang-in-mac-os-x-sierra-mojave). I use `homebrew` to use install both `llvm` and `libomp`, then update my path such that this version of clang++ is the default (see the link above for details). This, alongside correctly using `Eigen` set up with `git submodule update --init --recursive`, works on my local computer. 

