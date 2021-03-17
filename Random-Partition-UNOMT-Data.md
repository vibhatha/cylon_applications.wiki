## Note

Consider `pan_drugs_dragon7_PFP.tsv` and `pan_drugs_dragon7_ECFP.tsv` ignore the header and do the shuffle and split ops. 
The current code doesn't take that into consideration. 

```python
import pandas as pd

def test_split_files():
    import os
    path = '/home/vibhatha/data/uno_mt/small_data'

    files = os.listdir(path)
    files = ['pan_drugs_dragon7_PFP.tsv', 'pan_drugs_dragon7_ECFP.tsv']
    delimiters = ["\t", "\t", "\t", "\t", "\t", "\t"]
    print(files)
    num_processes = 4
    for file in files:
        file_path = os.path.join(path, file)
        new_file_path = os.path.join(path, file+"_shuffle")

        df = pd.read_csv(file_path, sep='\t',skiprows=1)
        df = df.sample(frac=1)

        num_samples = df.shape[0]
        samples_per_proc = num_samples // num_processes
        for proc_num in range(num_processes):
            start = proc_num * samples_per_proc
            end = start + samples_per_proc
            df_partition = df.iloc[start: end]
            df_partition.to_csv(new_file_path+str(proc_num), sep=',', index=False)


def test_split_files_2():    
    import os
    path = '/home/vibhatha/data/uno_mt/small_data'

    files = os.listdir(path)
    files = ['pan_drugs_dragon7_descriptors.tsv', 'combined_rnaseq_data_lincs1000_combat', 'combined_cl_metadata', 'combined.panther.targets']

    delimiters = ["\t", "\t", "\t", "\t", "\t", "\t"]
    print(files)
    num_processes = 4
    for file in files:
        file_path = os.path.join(path, file)
        new_file_path = os.path.join(path, file+"_shuffle")

        df = pd.read_csv(file_path, sep='\t')
        df = df.sample(frac=1)

        num_samples = df.shape[0]
        samples_per_proc = num_samples // num_processes
        for proc_num in range(num_processes):
            start = proc_num * samples_per_proc
            end = start + samples_per_proc
            df_partition = df.iloc[start: end]
            df_partition.to_csv(new_file_path+str(proc_num), sep=',', index=False)


test_split_files()
test_split_files_2()

```

## Torch with Cylon

```python
def test_torch_cylon():
    from pycylon.net import MPIConfig
    import torch.distributed as dist
    mpi_config = MPIConfig()
    world_size = int(os.environ['OMPI_COMM_WORLD_SIZE'])
    rank = int(os.environ['OMPI_COMM_WORLD_RANK'])
    dist.init_process_group("mpi", rank=rank, world_size=world_size)
    ctx = CylonContext(config=mpi_config, distributed=True)

    print(dist.get_rank(), dist.get_world_size())


test_torch_cylon()
```