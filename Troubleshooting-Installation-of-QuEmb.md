### Mac Installation of QuEmb:

In the newer versions of QuEmb, we use C++ to speed up integral transformations and greatly expand the system size limits for BE. This does require compilation, however.

When installing QuEmb on a Mac, you may run into issues because of the requirements of a C++ compiler and `OpenMP`. Even when correctly recursively cloning the code with all of the submodules, pip installing QuEmb may raise an error like: 

``Could NOT find OpenMP_CXX``

The disagreement between Apple's default clang++ compiler and OpenMP is apparently common. There are likely multiple ways to get around it. I (Leah) have installed clang with `llvm`, as suggested by this page on [stack overflow](https://stackoverflow.com/questions/43555410/enable-openmp-support-in-clang-in-mac-os-x-sierra-mojave). I use `homebrew` to use install both `llvm` and `libomp`, then update my path such that this version of clang++ is the default (see the link above for details). This, alongside correctly using `Eigen` set up with `git submodule update --init --recursive`, works on my local computer.

### How to install quemb on Engaging

If you have never used Engaging before, visit the [OnDemand Portal](https://engaging-ood.mit.edu/) and log in with your MIT Kerberos credentials. This will automatically initiate account creation for the Engaging Cluster.

In your terminal, log into Engaging with `ssh USERNAME@orcd-login001.mit.edu`

Install miniconda with

```
wget https://repo.anaconda.com/miniconda/Miniconda3-py312_25.9.1-3-Linux-x86_64.sh
bash Miniconda3-py312_25.9.1-3-Linux-x86_64.sh
```

Start an interactive session on a compute node `salloc -t 01:00:00 -p mit_normal`

```
git clone --recurse-submodules https://github.com/troyvvgroup/quemb
cd quemb
pip install -e .
```

You can test that quemb has installed correctly with `pip install pytest; cd tests; pytest test_chemfrag.py` or another test if you prefer

Don't forget to `exit` to end the interactive job and release the node when done

