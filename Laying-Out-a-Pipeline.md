# Introduction

The DHLLDV library and viewer is designed with dredging in mind, but it will work for any application involving particles transported in a newtonian fluid using centrifugal pumps. Indeed, the DHLLDV slurry transport framework came out of our need for better, comprehensive slurry transport models in dredging:

> In dredging, trenching, (deep sea) mining, drilling, tunnel boring and many other applications, sand, clay or rock
has to be excavated. The productions (and thus the dimensions) of the excavating equipment range from mm3/sec
\- cm3/sec to m3/sec. After the soil has been excavated it is usually transported hydraulically as a slurry over a short
(TSHD’s) or a long distance (CSD’s). Estimating the pressure losses and determining whether or not a bed will
occur in the pipeline is of great importance. Fundamental processes of sedimentation, initiation of motion and
erosion of the soil particles determine the transport process and the flow regimes. In all cases we have to deal with
soil and high density soil water mixtures and its fundamental behavior. [Preface to _Slurry Transport (3rd Edition) Fundamentals, A Historical Overview & The Delft Head Loss & Limit Deposit Velocity Framework, by Sape A Miedema_]

# The Python Objects

A Pipeline consists of:
* A name
* A Slurry()
* A list of Pipe() or Pump() objects

```python
Pipeline(name="test pipeline",
         pipe_list=[Pipe('Entrance', 0.6, 0, 0.5, -4.0),
                    Pipe(diameter=0.6, length=10.0, total_K=0.1, elev_change=5.0),
                    Ladder_Pump600,
                    Pipe('MP Suction', 0.5, 25.0, 0.1, 0.0),
                    Main_Pump500,
                    Pipe('MP Discharge', diameter=0.5, length=20.0, total_K=0.2, elev_change=-1.0),
                    Pipe('Discharge', diameter=0.5, length=1000.0, total_K=1.0, elev_change=1.0)],
         slurry=Slurry(Dp=0.5, fluid="salt"))
```
