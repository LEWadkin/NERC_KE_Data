READ ME

========================
General information
========================

Author: L E Wadkin (Newcastle University) and A Golightly (Durham University)
Contact: laura.wadkin@ncl.ac.uk
DOI: https://doi.org/10.25405/data.ncl.24787752
License: MIT
Last updated: 12/12/23
Related article: Estimating the reproduction number, R0, from individual-based models of tree disease spread

========================
Introductory information
========================
Files included in the data deposit: 

General details:
1) Matlab scripts for recreating the Figures 1-10, running the IBM and the inference scheme.
2) Additional function files, including the IBM and supporting functions for the inference scheme.
3) Previous output datasets for ease of recreating Figures 6-10.

File specific details: 

Matlab .m files:
Core script files:
1. Figure1_kernel_comparison.m : this Matlab script recreates Figure 1, a comparison of different infectious disease kernels that can be used in the IBM
2. Figure3_Figure4_analytic_R0_derivation.m : this Matlab script recreates Figure 3 and Figure 4, exploring different analytic approximations of the reproduction number R0 
3. Figure5_contact_tracing_R0_example : this Matlab script recreates Figure 5, in which one example simulation from the ABM is run and the approximate contact traced R0 is calcualted
4. Figure6_Figure7_contact_tracing_varying_b_and_l.m : this Matlab script recreates Figure 5 and 6, which run the IBM for varying epidemic parameters and plot the corresponding calculated R0 values
5. Figure8_inference : this Matlab script recreates Figure 8, taking simulations from the IBM and applying a computational inference scheme to estimate the epidemic parameters
6. Figure9_analytic_R0 : this Matlab script recreates Figure 9, comparing the analytic estimation of R0 to the contact traced estimations through the IBM
7. Figure10_ashdieback_simulation : this Matlab script recreates Figure 10, in which the IBM is run for parameters matching the UK ashdieback epidemic, and the different methods of estimating R0 are compared
Supporting function files:
IBM.m : the individual-based model function containing the epidemic regime
alphaSIR.m and betaSIR.m : functions defining the drift and diffusion of the SIR SDE
FmatSIR.m : the Jacobian matrix H_t required for the LNA inference scheme
LNAinf_direct.m : the LNA inference scheme 
LNAloglike.m : the LNA log likelihood required by LNAinf_direct
logmvnpdf.m, rmvn.m, sqrtmat.m : functions for calculating the probability density of a log multivariate normal distribution, random numbers from a multivariate normal distribution, and square rooting a matrix
shadedErrorBar.m : by Rob Campbell https://github.com/raacampbell/shadedErrorBar for drawing shaded error bars in plotting
tstep.m : time steps forward the deterministic part of the SDE, used in LNAinf_direct.m

Additional data files (optional uploads for script files 4, 6 and 7):
b_looping_500_runs and r_looping_500_runs : previous output from 4. storing R0 values for the IBM ran with different infectious parameters
mortality_output_changing_b_500runs : previous output from 6. storing mortality measurings for the IBM ran at varying b values
primary_infection_history_b148_500runs : previous output from 6. storing the infectious history of a single infectious individual in the IBM as b is increased
primary_infection_history_increasingl_500runs : previous output from 6. storing the infectious history of a single infectious individual in the IBM as l is increased
ashdieback_output_b_all : previous output from 7. storing R0 values through the estimation methods.


========================== 
Methodological information
==========================
All of the data here is simulated from the software provided. 
