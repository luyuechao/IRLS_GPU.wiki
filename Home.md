# Benchmark

##Hardware
* CPU: Intel Xeon 2x6-Core @2.66 GHz, 32GB DDR3 memory
* GPU: NVIDIA GeForce GTX TITAN X 12GB

##Software
* CPU: Eigen 3.2.9 BLAS with MKL 16
* GPU: CUDA 7.5 BLAS with MAGMA 2.1

##Test 1: Solving least squares with QR decomposition on CPU and GPU
Least squares solution by QR decomposition with column pivoting (QRCP) is tested by different shapes and sizes of matrices.
Fig.1(a) and (b) show that GPU have advatange in calculating squarelike matrices. While Fig.1(c) shows that for tall-skinny matrices (column = 6), CPU is faster due to higher performance of sequential processing.
[[images/QRCP_CPU_VS_GPU.png]]
Figure 1: QRCP benchmark

##Test 2: Iteratively Reweighted Least-squares (IRLS) 
Different from test 1, IRLS performance is metered by calculation time instead of GFLOPS, because GPU and CPU implementation has different number of iterations before convergence. The tag on the figure shows the number of iterations before convergence.
* Test condition 
    1. 1/3 of the sample points are corrupted.
    2. The iteration limit is set to 1000.
[[images/IRLS.png]]
Figure2 : IRLS benchmark

The result shows that GPU implementation can not handle tall-skinny matrix problem (M>>N) better than CPU. In some conditions, GPU does converge under 1000 iterations. CPU solution shows faster and more robust than GPU for M>>N condition. 

The least squares solution on GPU by QRCP is solved by [magma_sgels3_gpu()](http://icl.cs.utk.edu/projectsfiles/magma/doxygen/group__magma__gels.html#ga6102400f064b371575a8f575eb5cf0de) provided by MAGMA. The least squares function provided by cusolver also shows inclination of being difficult to converge.


