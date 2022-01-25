To profile the framework, use the script 'time_ERHG_graded.py'. The script contains a simple function that creates a slurry object, then changes the D50 6 times, and stores a random im value from the generated curves. The Slurry object creates curves with 100 points, and the D50 is changed 6 times so `Slurry.generate_curves` is called 6 times; `DHLLDV_framework.ERHG_graded` is called twice in `generate_curves` (once with `Cvt_eq_Cvs=False` and once with `Cvt_eq_Cvs=True`), for a total of 1200 calls to `ERHG_graded`.

The script first prints the time to run the function 10 times, then prints cProfile results for a single execution. 

```
(venv) PS C:\Users\you\DHLLDV> python .\Scripts\time_ERHG_graded.py
7.884186100000079
         1242825 function calls in 1.185 seconds

   Ordered by: cumulative time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        1    0.000    0.000    1.185    1.185 time_ERHG_graded.py:7(ex_slurry)
        6    0.000    0.000    1.185    0.198 SlurryObj.py:146(im_curves)
        6    0.000    0.000    1.185    0.198 SlurryObj.py:276(generate_curves)
        6    0.000    0.000    1.096    0.183 SlurryObj.py:215(generate_Erhg_curves)
     1200    0.045    0.000    0.994    0.001 DHLLDV_framework.py:393(Erhg_graded)
        6    0.002    0.000    0.779    0.130 SlurryObj.py:238(<listcomp>)
     6600    0.015    0.000    0.761    0.000 DHLLDV_framework.py:265(Cvt_Erhg)
     7200    0.010    0.000    0.576    0.000 DHLLDV_framework.py:249(Cvs_from_Cvt)
     6600    0.059    0.000    0.567    0.000 DHLLDV_framework.py:186(slip_ratio)
     7200    0.440    0.000    0.499    0.000 DHLLDV_framework.py:79(LDV)
    13800    0.048    0.000    0.449    0.000 DHLLDV_framework.py:20(Cvs_Erhg)
    14134    0.012    0.000    0.235    0.000 stratified.py:136(fb_Erhg)
        6    0.002    0.000    0.219    0.037 SlurryObj.py:234(<listcomp>)
    14134    0.017    0.000    0.210    0.000 stratified.py:122(fb_head_loss)
    14134    0.040    0.000    0.193    0.000 stratified.py:95(fb_pressure_loss)
    13800    0.015    0.000    0.097    0.000 heterogeneous.py:92(Erhg)
       12    0.000    0.000    0.084    0.007 SlurryObj.py:261(generate_LDV_curves)
    14134    0.012    0.000    0.082    0.000 stratified.py:21(perimeters)
    14134    0.007    0.000    0.067    0.000 stratified.py:16(beta)
       12    0.001    0.000    0.061    0.005 SlurryObj.py:264(<listcomp>)
    13800    0.039    0.000    0.061    0.000 homogeneous.py:123(Erhg)
    14140    0.035    0.000    0.060    0.000 DHLLDV_Utils.py:23(__getitem__)
```