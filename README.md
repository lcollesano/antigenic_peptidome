# Antigenic_peptidome

Repository for the paper: Predicting the antigenic peptidome (Collesano et al. 2026)

RNAseq data curation in repository:

https://github.com/vierocka/mappability-correction/tree/main/Collesano2026


Cell lines: 

- JY (HLA-A02:01/HLA-B07:02)
- HCT116 (HLA-A02:01)
- HCC1937(HLA-B07:02)
 -------------
MS DATA FROM: 
Bassani-Sternberg, Michal, et al. "Mass spectrometry of human leukocyte antigen class I peptidomes reveals strong effects of protein abundance and turnover on antigen presentation*[S]." Molecular & Cellular Proteomics 14.3 (2015): 658-673.

P_chop_cterm: cleavage rate from the tool Pepsickle (Weeder, Benjamin R., et al. "pepsickle rapidly and accurately predicts proteasomal cleavage sites for improved neoantigen identification." Bioinformatics 37.21 (2021): 3723-3733.)

Mean_TPM_corrected: gene expression level proxy   (see https://github.com/vierocka/mappability-correction/tree/main/Collesano2026)

prod_cterm: Mean_TPM_corrected*P_chop_cterm

---------
Function parameters: 

$K$ : kd

$K^{er}_+$: kin

$K^{er}_-$: kout

$K^{s0}_+$ : kstep   

$K^{s}_+$ : kexp   

$K^s_-$  : kload

$\sigma_M^{-1}$: sigmaM

$N^s_{\max}$ : Nmax

$\rho^{\rm cy}$ :  A0

$C$ : C

---------

Functions list:

q_er: compute ER transmission factor

M_factor: compute $\sigma_M^{-1}$

S_factor: compute $\sigma_S^{-1}$

solve_sigmas: solve saturation factor self-consistently

transmission_factor: solve the saturation factors and compute transmission factor q given the input parameters

transmission_factor_short: compute transmission factor q given the input parameters (must give $\sigma_M$ and $\sigma_s$).
