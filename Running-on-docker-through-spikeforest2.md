*For windows users, you need to run it through [Ubuntu 18.04 LTS App](https://www.microsoft.com/en-us/p/ubuntu-1804-lts/9n9tngvndl3q?activetab=pivot:overviewtab)

1. Run `conda create -n spikeforest2 python=3.7 -y`
2. Run `conda activate spikeforest2`
3. Run `git clone https://github.com/flatironinstitute/spikeforest2`
4. Run `cd spikeforest2`
5. Run `pip install -e .`
6. Run an example file provided `python working/tests/test_ironclust_tetrode.py`