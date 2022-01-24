I calculate hours to date using the [git-pandas](https://github.com/wdm0006/git-pandas) library. 

As of 24 January, 2022, 129 hours.

```
(env) ...\DHLLDV> pip install git-pandas
...

(env) ...\DHLLDV> ipython


In [3]: from gitpandas import Repository

In [4]: pd = Repository(working_dir = '.', verbose = True)
Repository [DHLLDV] instantiated at directory: .

In [6]: pd.hours_estimate()
Out[6]:
         committer       hours
0  Robert Ramsdell   22.253333
1           GitHub    8.868889
2         rcriii42  106.677222
3           rcriii    0.500000
```