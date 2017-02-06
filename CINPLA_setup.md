The following steps need to be performed to set up Expipe in CINPLA:

- [Setup Norstore](CINPLA_setup_Norstore)
- [Mount Norstore](CINPLA_mount_Norstore)
- [Install Anaconda](https://www.continuum.io/downloads)
- Open a terminal with Anaconda
- Install expipe and the other applications: `conda install expipe expipe-browser exdir-browser`
- Open Jupyter Notebook: `jupyter notebook`
- Configure expipe by running the following code in the notebook. Add your email and password before running the code.

```python
import expipe
expipe.configure(
    data_path="Z:\norstore",
    email="",
    password="",
    url_prefix="expipe-26506",
    api_key="AIzaSyAjGqZwiCKS2333m820e9UdZ7jbnkfEpjw"
)
```
You might need to change the data_path if you have a different path to Norstore. On Linux this should be `/media/norstore`.