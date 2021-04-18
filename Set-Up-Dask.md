# Set Up Dask Cluster

1. Install Dask with the full installation
2. Install all other required libraries

## Setting Up Dask Scheduler

In `terminal 1` run the following

```bash
dask-scheduler
```

Then look for the IP and the port provided by the started scheduler. 
This is required when we start the workers. It will be shown as follows. 


```bash
distributed.scheduler - INFO - Clear task state
distributed.scheduler - INFO -   Scheduler at:   tcp://192.168.0.10:8786

```

## Setting Up Dask Workers

In `terminal 2` run the following

```bash
dask-worker <ip>:<port>
```

# Example Dask Workload


```python
from dask.distributed import Client, progress
import dask
import dask.dataframe as dd


def func():
    df = dask.datasets.timeseries()
    df2 = df[df.y > 0]
    df3 = df2.groupby('name').x.std()
    computed_df = df3.compute()
    return computed_df


client = Client('192.168.0.10:8786')
print(client)

future = client.submit(func)

result = future.result()

print(result)
```

## SSH Tunnelling to the Dask Dashboard

```bash
ssh -L 8787:v-014:8787 -i ~/.ssh/id_rsa vlabeyko@victor.futuresystems.org
```

# References

1. https://coderzcolumn.com/tutorials/python/dask-distributed-parallel-processing-in-python