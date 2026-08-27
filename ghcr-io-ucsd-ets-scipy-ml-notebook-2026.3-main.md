|    | createdAt           | CMD                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | hSize   | hcumSize   | elapsed   | Tags                                                    |
|---:|:--------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|:-----------|:----------|:--------------------------------------------------------|
|  0 | 2026-06-08 05:00:20 | `RUN  mamba install --yes     'r-base'     'r-caret'     'r-crayon'     'r-devtools'     'r-e1071'     'r-forecast'     'r-hexbin'     'r-htmltools'     'r-htmlwidgets'     'r-irkernel'     'r-nycflights13'     'r-randomforest'     'r-rcurl'     'r-rmarkdown'     'r-rodbc'     'r-rsqlite'     'r-shiny'     'r-tidymodels'     'r-tidyverse'     'rpy2'     'unixodbc' &&     mamba clean --all -f -y &&     fix-permissions "${CONDA_DIR}" &&     fix-permissions "/home/${NB_USER}" # buildkit` | 1.7 GB  | 6.9 GB     |           | ['quay.io/jupyter/datascience-notebook:python-3.13.13'] |
| 26 | 2026-08-27 18:06:44 | `WORKDIR /home/jovyan`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | 0 B     | 8.0 GB     | 0s        | ['ghcr.io/ucsd-ets/datascience-notebook:2026.3-main']   |
| 44 | 2026-08-27 18:21:08 | `10 CUDA_VERSION=12.6 CUDNN_VERSION=9.5.1.17 KERAS_VERSION=3.15.1 LIBNVINFER=7.2.2 LIBNVINFER_MAJOR_VERSION=7 PROTOBUF_VERSION=7.36.0 TENSORFLOW_VERSION=2.20.0 TENSORRT_VERSION=10.9.0.34 TF_KERAS_VERSION=2.20.1 TORCH_VERSION=2.6.0  . /tmp/activate.sh`                                                                                                                                                                                                                                               | 1.5 kB  | 20.5 GB    | 1s        | ['ghcr.io/ucsd-ets/scipy-ml-notebook:2026.3-main']      |

## Python Version

```
Python 3.13.13
```



## pip Packages

<details>
<summary>Details</summary>

```
Package                        Version
------------------------------ ------------
absl-py                        2.5.0
accelerate                     1.14.0
aiohappyeyeballs               2.6.2
aiohttp                        3.13.5
aiosignal                      1.4.0
alembic                        1.18.4
altair                         6.1.0
annotated-doc                  0.0.5
annotated-types                0.7.0
anyio                          4.13.0
appdirs                        1.4.4
archspec                       0.2.5
argon2-cffi                    25.1.0
argon2-cffi-bindings           25.1.0
array_record                   0.8.3
arrow                          1.4.0
asttokens                      3.0.1
astunparse                     1.6.3
async-generator                1.10
async-lru                      2.3.0
attrs                          26.1.0
babel                          2.18.0
backports.zstd                 1.5.0
beautifulsoup4                 4.15.0
bleach                         6.4.0
blinker                        1.9.0
bokeh                          3.9.0
boltons                        25.0.0
Bottleneck                     1.4.2
branca                         0.8.2
Brotli                         1.2.0
build                          1.5.0
cached-property                1.5.2
certifi                        2026.5.20
certipy                        0.2.3
cffi                           2.0.0
charset-normalizer             3.4.7
click                          8.5.0
cloudpickle                    3.1.2
colorama                       0.4.6
comm                           0.2.3
conda                          26.5.2
conda_index                    0.11.0
conda-libmamba-solver          26.4.2
conda-lockfiles                0.2.0
conda-package-handling         2.4.0
conda_package_streaming        0.12.0
conda-pypi                     0.9.0
conda-rattler-solver           0.1.0
conda-self                     0.2.0
contourpy                      1.3.3
cryptography                   48.0.0
cuda-bindings                  12.9.7
cuda-pathfinder                1.6.0
cuda-python                    12.9.0
cycler                         0.12.1
Cython                         3.2.5
cytoolz                        1.1.0
dask                           2026.3.0
datascience                    0.18.1
datasets                       5.0.1
debugpy                        1.8.21
decorator                      5.3.1
defusedxml                     0.7.1
dill                           0.4.1
distributed                    2026.3.0
distro                         1.9.0
dm-tree                        0.1.10
docstring_parser               0.18.0
dpkt                           1.9.8
einops                         0.8.2
env-backup                     0.0.3
et_xmlfile                     2.0.0
etils                          1.14.0
exceptiongroup                 1.3.1
executing                      2.2.1
fastjsonschema                 2.21.2
filelock                       3.29.1
flatbuffers                    25.12.19
folium                         0.20.0
fonttools                      4.63.0
fqdn                           1.5.1
frozendict                     2.4.7
frozenlist                     1.8.0
fsspec                         2026.4.0
gast                           0.7.0
gitdb                          4.0.12
GitPython                      3.1.50
gmpy2                          2.3.0
google-pasta                   0.2.0
googleapis-common-protos       1.75.2
GPUtil                         1.4.0
greenlet                       3.5.1
grpcio                         1.83.0
h11                            0.16.0
h2                             4.3.0
h5py                           3.16.0
hf-xet                         1.6.0
hpack                          4.1.0
httpcore                       1.0.9
httpx                          0.28.1
huggingface_hub                1.29.0
hyperframe                     6.1.0
idna                           3.17
imagecodecs                    2026.6.6
imageio                        2.37.0
immutabledict                  4.3.1
importlib_metadata             9.0.0
importlib_resources            7.1.0
iniconfig                      2.3.0
installer                      1.0.1
ipykernel                      7.2.0
ipympl                         0.10.0
ipython                        9.14.1
ipython_genutils               0.2.0
ipython_pygments_lexers        1.1.1
ipywidgets                     8.1.8
isoduration                    20.11.0
jedi                           0.19.2
Jinja2                         3.1.6
joblib                         1.5.3
json5                          0.14.0
jsonpatch                      1.33
jsonpointer                    3.1.1
jsonschema                     4.26.0
jsonschema-specifications      2025.9.1
jupyter_client                 8.9.0
jupyter_core                   5.9.1
jupyter-events                 0.12.1
jupyter-lsp                    2.3.1
jupyter-pluto-proxy            0.1.2
jupyter-resource-usage         1.3.0
jupyter_server                 2.14.2
jupyter_server_proxy           4.5.0
jupyter_server_terminals       0.5.4
jupyter-telemetry              0.1.0
jupyterhub                     4.1.5
jupyterlab                     4.2.4
jupyterlab_fasta               3.3.0
jupyterlab_geojson             3.4.0
jupyterlab_git                 0.53.0
jupyterlab-git-core            0.53.0
jupyterlab_latex               4.4.0
jupyterlab-mathjax3            4.3.0
jupyterlab_pygments            0.3.0
jupyterlab_rise                0.43.1
jupyterlab_server              2.28.0
jupyterlab_widgets             3.0.16
keras                          3.15.1
kiwisolver                     1.5.0
lark                           1.3.1
lazy-loader                    0.5
libclang                       18.1.1
libmambapy                     2.8.0
llvmlite                       0.47.0
locket                         1.0.0
lz4                            4.4.5
Mako                           1.3.12
Markdown                       3.10.3
markdown-it-py                 4.2.0
MarkupSafe                     3.0.3
matplotlib                     3.10.9
matplotlib-inline              0.2.2
mdurl                          0.1.2
menuinst                       2.4.2
mistune                        3.2.1
ml_dtypes                      0.6.0
mock                           5.2.0
mpmath                         1.3.0
msgpack                        1.1.2
multidict                      6.7.1
multiprocess                   0.70.19
munkres                        1.1.4
namex                          0.1.0
narwhals                       2.22.1
nbclassic                      1.1.0
nbclient                       0.11.0
nbconvert                      7.16.4
nbdime                         4.0.4
nbformat                       5.10.4
nbgitpuller                    1.3.0
nbgrader                       0.9.3
nest_asyncio                   1.6.0
networkx                       3.6.1
nltk                           3.10.3
nose                           1.3.7
notebook                       7.2.1
notebook_shim                  0.2.4
numba                          0.65.1
numexpr                        2.14.1
numpy                          2.4.6
nvidia-cublas-cu12             12.6.4.1
nvidia-cuda-cupti-cu12         12.6.80
nvidia-cuda-nvcc-cu12          12.9.86
nvidia-cuda-nvrtc-cu12         12.6.77
nvidia-cuda-runtime-cu12       12.6.77
nvidia-cudnn-cu12              9.5.1.17
nvidia-cufft-cu12              11.3.0.4
nvidia-curand-cu12             10.3.7.77
nvidia-cusolver-cu12           11.7.1.2
nvidia-cusparse-cu12           12.5.4.2
nvidia-cusparselt-cu12         0.6.3
nvidia-nccl-cu12               2.21.5
nvidia-nvjitlink-cu12          12.6.85
nvidia-nvtx-cu12               12.6.77
oauthlib                       3.3.1
opencv-contrib-python-headless 5.0.0.93
opencv-python                  5.0.0.93
openpyxl                       3.1.5
opt_einsum                     3.4.0
optree                         0.20.0
overrides                      7.7.0
packaging                      26.2
pamela                         1.2.0
pandas                         3.0.3
pandocfilters                  1.5.0
parso                          0.8.7
partd                          1.4.2
patsy                          1.0.2
pexpect                        4.9.0
pillow                         12.2.0
pip                            26.1.2
platformdirs                   4.10.0
plotly                         7.0.0
pluggy                         1.6.0
prometheus_client              0.25.0
promise                        2.3
prompt_toolkit                 3.0.52
propcache                      0.5.2
protobuf                       7.36.0
psutil                         7.2.2
ptyprocess                     0.7.0
pure_eval                      0.2.3
py-cpuinfo                     9.0.0
py-rattler                     0.23.2
pyarrow                        24.0.0
pycocotools                    2.0.11
pycosat                        0.6.6
pycparser                      3.0
pydantic                       2.13.4
pydantic_core                  2.46.4
Pygments                       2.20.0
PyJWT                          2.13.0
pynndescent                    0.6.0
pyparsing                      3.3.2
pyproject_hooks                1.2.0
PyQt5                          5.15.11
PyQt5-Qt5                      5.15.19
PyQt5_sip                      12.19.0
PySocks                        1.7.1
pytest                         9.1.1
python-dateutil                2.9.0.post0
python-json-logger             3.2.1
PyYAML                         6.0.3
pyzmq                          27.1.0
RapidFuzz                      3.14.5
referencing                    0.37.0
regex                          2026.7.19
requests                       2.34.2
rfc3339_validator              0.1.4
rfc3986-validator              0.1.1
rfc3987-syntax                 1.1.0
rich                           15.0.0
rpds-py                        2026.5.1
rpy2                           3.6.7
rpy2-rinterface                3.6.6
rpy2-robjects                  3.6.5
ruamel.yaml                    0.18.17
ruamel.yaml.clib               0.2.15
safetensors                    0.8.0
scapy                          2.7.0
scikit-image                   0.26.0
scikit-learn                   1.9.0
scipy                          1.17.1
seaborn                        0.13.2
Send2Trash                     2.1.0
setuptools                     82.0.1
shellingham                    1.5.4
simpervisor                    1.0.0
simple-parsing                 0.1.9
six                            1.17.0
smmap                          5.0.3
sniffio                        1.3.1
sortedcontainers               2.4.0
soupsieve                      2.8.4
SQLAlchemy                     2.0.50
stack_data                     0.6.3
statsmodels                    0.14.6
sympy                          1.13.1
tables                         3.11.1
tblib                          3.2.2
tensorboard                    2.20.0
tensorboard-data-server        0.7.2
tensorflow                     2.20.0
tensorflow-datasets            4.9.10
tensorflow-metadata            1.21.0
tensorrt                       10.9.0.34
tensorrt_cu12                  10.9.0.34
tensorrt_cu12_bindings         10.9.0.34
tensorrt_cu12_libs             10.9.0.34
termcolor                      3.3.0
terminado                      0.18.1
tf_keras                       2.20.1
threadpoolctl                  3.6.0
tifffile                       2026.6.1
timeout-decorator              0.5.0
timm                           1.0.28
tinycss2                       1.4.0
tokenizers                     0.23.1
toml                           0.10.2
tomli                          2.4.1
toolz                          1.1.0
torch                          2.6.0+cu126
torchaudio                     2.6.0+cu126
torchvision                    0.21.0+cu126
tornado                        6.5.6
tqdm                           4.68.1
traitlets                      5.15.1
transformers                   5.16.1
triton                         3.2.0
truststore                     0.10.4
typer                          0.27.1
typing_extensions              4.15.0
typing-inspection              0.4.2
typing_utils                   0.1.0
tzdata                         2026.2
tzlocal                        5.3.1
umap-learn                     0.5.12
unearth                        0.18.2
uri-template                   1.3.0
urllib3                        2.7.0
uv                             0.12.6
wcwidth                        0.8.0
webcolors                      25.10.0
webencodings                   0.5.1
websocket-client               1.9.0
Werkzeug                       3.1.8
wheel                          0.48.0
widgetsnbextension             4.0.15
wrapt                          2.3.0
xlrd                           2.0.2
xxhash                         4.0.1
xyzservices                    2026.3.0
yarl                           1.24.2
zict                           3.0.0
zipp                           4.1.0
zstandard                      0.25.0
```
</details>




## CUDA Version

```
cuda-bindings                       12.9.7           pypi_0                   pypi
cuda-pathfinder                     1.6.0            pypi_0                   pypi
cuda-python                         12.9.0           pypi_0                   pypi
nvidia-cuda-cupti-cu12              12.6.80          pypi_0                   pypi
nvidia-cuda-nvcc-cu12               12.9.86          pypi_0                   pypi
nvidia-cuda-nvrtc-cu12              12.6.77          pypi_0                   pypi
nvidia-cuda-runtime-cu12            12.6.77          pypi_0                   pypi
nvidia-cudnn-cu12                   9.5.1.17         pypi_0                   pypi
nvidia-nccl-cu12                    2.21.5           pypi_0                   pypi
```



## Conda Info

```

     active environment : None
       user config file : /home/jovyan/.condarc
 populated config files : /opt/conda/.condarc
          conda version : 26.5.2
    conda-build version : not installed
         python version : 3.13.13.final.0
                 solver : libmamba (default)
       virtual packages : __archspec=1=skylake_avx512
                          __conda=26.5.2=0
                          __glibc=2.39=0
                          __linux=6.1.147=0
                          __unix=0=0
       base environment : /opt/conda  (writable)
      conda av data dir : /opt/conda/etc/conda
  conda av metadata url : None
           channel URLs : https://conda.anaconda.org/conda-forge/linux-64
                          https://conda.anaconda.org/conda-forge/noarch
          package cache : /opt/conda/pkgs
                          /home/jovyan/.conda/pkgs
       envs directories : /opt/conda/envs
                          /home/jovyan/.conda/envs
    temporary directory : /tmp
               platform : linux-64
             user-agent : conda/26.5.2 requests/2.34.2 CPython/3.13.13 Linux/6.1.147-172.266.amzn2023.x86_64 ubuntu/24.04.4 glibc/2.39 solver/libmamba conda-libmamba-solver/26.4.2 libmambapy/2.8.0
                UID:GID : 1000:100
             netrc file : None
           offline mode : False
```



## Conda Packages

<details>
<summary>Details</summary>

```
# packages in environment at /opt/conda:
#
# Name                              Version          Build                    Channel
_openmp_mutex                       4.5              20_gnu                   conda-forge
_python_abi3_support                1.0              hd8ed1ab_2               conda-forge
_r-mutex                            1.0.1            anacondar_1              conda-forge
absl-py                             2.5.0            pypi_0                   pypi
accelerate                          1.14.0           pypi_0                   pypi
aiohappyeyeballs                    2.6.2            pyhd8ed1ab_0             conda-forge
aiohttp                             3.13.5           py313hd6074c6_0          conda-forge
aiosignal                           1.4.0            pyhd8ed1ab_0             conda-forge
alembic                             1.18.4           pyhcf101f3_0             conda-forge
altair                              6.1.0            pyhd8ed1ab_0             conda-forge
annotated-doc                       0.0.5            pypi_0                   pypi
annotated-types                     0.7.0            pyhd8ed1ab_1             conda-forge
anyio                               4.13.0           pyhcf101f3_0             conda-forge
aom                                 3.14.1           pl5321h039972f_1         conda-forge
appdirs                             1.4.4            pypi_0                   pypi
archspec                            0.2.5            pyhd8ed1ab_0             conda-forge
argon2-cffi                         25.1.0           pyhd8ed1ab_0             conda-forge
argon2-cffi-bindings                25.1.0           py313h07c4f96_2          conda-forge
array-record                        0.8.3            pypi_0                   pypi
arrow                               1.4.0            pyhcf101f3_0             conda-forge
asttokens                           3.0.1            pyhd8ed1ab_0             conda-forge
astunparse                          1.6.3            pypi_0                   pypi
async-generator                     1.10             pypi_0                   pypi
async-lru                           2.3.0            pyhcf101f3_0             conda-forge
attrs                               26.1.0           pyhcf101f3_0             conda-forge
aws-c-auth                          0.10.1           ha62d5e7_3               conda-forge
aws-c-cal                           0.9.13           h2c9d079_1               conda-forge
aws-c-common                        0.12.6           hb03c661_0               conda-forge
aws-c-compression                   0.3.2            h8b1a151_0               conda-forge
aws-c-event-stream                  0.7.0            h9b893ba_0               conda-forge
aws-c-http                          0.10.13          h4bacb7b_0               conda-forge
aws-c-io                            0.26.3           hb18f61d_2               conda-forge
aws-c-mqtt                          0.15.2           hc1936db_2               conda-forge
aws-c-s3                            0.12.2           he6ee468_1               conda-forge
aws-c-sdkutils                      0.2.4            h8b1a151_4               conda-forge
aws-checksums                       0.2.10           h8b1a151_0               conda-forge
aws-crt-cpp                         0.38.3           h745e52d_1               conda-forge
aws-sdk-cpp                         1.11.747         h41c0014_4               conda-forge
azure-core-cpp                      1.16.2           h206d751_0               conda-forge
azure-identity-cpp                  1.13.3           hed0cdb0_1               conda-forge
azure-storage-blobs-cpp             12.17.0          hf824e48_1               conda-forge
azure-storage-common-cpp            12.13.0          ha7a2c86_0               conda-forge
azure-storage-files-datalake-cpp    12.15.0          h1e5b466_0               conda-forge
babel                               2.18.0           pyhcf101f3_1             conda-forge
backports.zstd                      1.5.0            py313h18e8e13_0          conda-forge
beautifulsoup4                      4.15.0           pyha770c72_0             conda-forge
binutils_impl_linux-64              2.45.1           default_hfdba357_102     conda-forge
blas                                2.308            openblas                 conda-forge
blas-devel                          3.11.0           8_h1ea3ea9_openblas      conda-forge
bleach                              6.4.0            pyhcf101f3_0             conda-forge
bleach-with-css                     6.4.0            hac0b51c_0               conda-forge
blinker                             1.9.0            pyhff2d567_0             conda-forge
blosc                               1.21.6           he440d0b_1               conda-forge
bokeh                               3.9.0            pyhd8ed1ab_0             conda-forge
boltons                             25.0.0           pyhd8ed1ab_0             conda-forge
bottleneck                          1.4.2            pypi_0                   pypi
branca                              0.8.2            pypi_0                   pypi
brotli                              1.2.0            hed03a55_1               conda-forge
brotli-bin                          1.2.0            hb03c661_1               conda-forge
brotli-python                       1.2.0            py313hf159716_1          conda-forge
brunsli                             0.1              hd1e3526_2               conda-forge
bwidget                             1.10.1           ha770c72_1               conda-forge
bzip2                               1.0.8            hda65f42_9               conda-forge
c-ares                              1.34.6           hb03c661_0               conda-forge
c-blosc2                            3.1.2            hc31b594_0               conda-forge
ca-certificates                     2026.5.20        hbd8a1cb_0               conda-forge
cached-property                     1.5.2            hd8ed1ab_1               conda-forge
cached_property                     1.5.2            pyha770c72_1             conda-forge
cairo                               1.18.4           he90730b_1               conda-forge
certifi                             2026.5.20        pyhd8ed1ab_0             conda-forge
certipy                             0.2.3            pyhcf101f3_0             conda-forge
cffi                                2.0.0            py313hf46b229_1          conda-forge
charls                              2.4.3            hecca717_0               conda-forge
charset-normalizer                  3.4.7            pyhd8ed1ab_0             conda-forge
click                               8.5.0            pypi_0                   pypi
cloudpickle                         3.1.2            pyhcf101f3_1             conda-forge
colorama                            0.4.6            pyhd8ed1ab_1             conda-forge
comm                                0.2.3            pyhe01879c_0             conda-forge
conda                               26.5.2           py313h78bf25f_0          conda-forge
conda-index                         0.11.0           pyhd8ed1ab_0             conda-forge
conda-libmamba-solver               26.4.2           pyhd8ed1ab_0             conda-forge
conda-lockfiles                     0.2.0            pyhd8ed1ab_0             conda-forge
conda-package-handling              2.4.0            pyh7900ff3_2             conda-forge
conda-package-streaming             0.12.0           pyhd8ed1ab_0             conda-forge
conda-pypi                          0.9.0            py313h78bf25f_3          conda-forge
conda-rattler-solver                0.1.0            pyhcf101f3_0             conda-forge
conda-self                          0.2.0            pyhd8ed1ab_0             conda-forge
contourpy                           1.3.3            py313hc8edb43_4          conda-forge
cpp-expected                        1.3.1            h171cf75_0               conda-forge
cpython                             3.13.13          py313hd8ed1ab_100        conda-forge
cryptography                        48.0.0           py313heb322e3_0          conda-forge
cuda-bindings                       12.9.7           pypi_0                   pypi
cuda-pathfinder                     1.6.0            pypi_0                   pypi
cuda-python                         12.9.0           pypi_0                   pypi
curl                                8.20.0           hcf29cc6_0               conda-forge
cycler                              0.12.1           pyhcf101f3_2             conda-forge
cython                              3.2.5            py313hc80a56d_0          conda-forge
cytoolz                             1.1.0            py313h07c4f96_2          conda-forge
dask                                2026.3.0         pyhc364b38_0             conda-forge
dask-core                           2026.3.0         pyhc364b38_0             conda-forge
datascience                         0.18.1           pypi_0                   pypi
datasets                            5.0.1            pypi_0                   pypi
dav1d                               1.2.1            hd590300_0               conda-forge
debugpy                             1.8.21           py313h5d5ffb9_0          conda-forge
decorator                           5.3.1            pyhd8ed1ab_0             conda-forge
defusedxml                          0.7.1            pyhd8ed1ab_0             conda-forge
dill                                0.4.1            pyhcf101f3_0             conda-forge
distributed                         2026.3.0         pyhc364b38_0             conda-forge
distro                              1.9.0            pyhd8ed1ab_1             conda-forge
dm-tree                             0.1.10           pypi_0                   pypi
docstring-parser                    0.18.0           pypi_0                   pypi
dpkt                                1.9.8            pypi_0                   pypi
einops                              0.8.2            pypi_0                   pypi
env-backup                          0.0.3            pypi_0                   pypi
et_xmlfile                          2.0.0            pyhd8ed1ab_1             conda-forge
etils                               1.14.0           pypi_0                   pypi
exceptiongroup                      1.3.1            pyhd8ed1ab_0             conda-forge
executing                           2.2.1            pyhd8ed1ab_0             conda-forge
filelock                            3.29.1           pyhd8ed1ab_0             conda-forge
flatbuffers                         25.12.19         pypi_0                   pypi
fmt                                 12.1.0           hff5e90c_0               conda-forge
folium                              0.20.0           pypi_0                   pypi
font-ttf-dejavu-sans-mono           2.37             hab24e00_0               conda-forge
font-ttf-inconsolata                3.000            h77eed37_0               conda-forge
font-ttf-source-code-pro            2.038            h77eed37_0               conda-forge
font-ttf-ubuntu                     0.83             h77eed37_3               conda-forge
fontconfig                          2.18.1           h27c8c51_0               conda-forge
fonts-conda-ecosystem               1                0                        conda-forge
fonts-conda-forge                   1                hc364b38_1               conda-forge
fonttools                           4.63.0           py313h3dea7bd_0          conda-forge
fqdn                                1.5.1            pyhd8ed1ab_1             conda-forge
freetype                            2.14.3           ha770c72_0               conda-forge
fribidi                             1.0.16           hb03c661_0               conda-forge
frozendict                          2.4.7            py313h07c4f96_0          conda-forge
frozenlist                          1.8.0            py313h6b9daa2_0          conda-forge
fsspec                              2026.4.0         pyhd8ed1ab_0             conda-forge
gast                                0.7.0            pypi_0                   pypi
gcc_impl_linux-64                   15.2.0           he0086c7_19              conda-forge
gflags                              2.2.2            h5888daf_1005            conda-forge
gfortran_impl_linux-64              15.2.0           h281d09f_19              conda-forge
giflib                              5.2.2            hd590300_0               conda-forge
gitdb                               4.0.12           pyhd8ed1ab_0             conda-forge
gitpython                           3.1.50           pyhd8ed1ab_0             conda-forge
glog                                0.7.1            hbabe93e_0               conda-forge
gmp                                 6.3.0            hac33072_2               conda-forge
gmpy2                               2.3.0            py313h86d8783_1          conda-forge
google-pasta                        0.2.0            pypi_0                   pypi
googleapis-common-protos            1.75.2           pypi_0                   pypi
gputil                              1.4.0            pypi_0                   pypi
graphite2                           1.3.15           hecca717_0               conda-forge
greenlet                            3.5.1            py313h5d5ffb9_0          conda-forge
grpcio                              1.83.0           pypi_0                   pypi
gsl                                 2.7              he838d99_0               conda-forge
gxx_impl_linux-64                   15.2.0           hda75c37_19              conda-forge
h11                                 0.16.0           pyhcf101f3_1             conda-forge
h2                                  4.3.0            pyhcf101f3_0             conda-forge
h5py                                3.16.0           nompi_py313h22c32d4_102  conda-forge
harfbuzz                            14.2.1           h6083320_0               conda-forge
hdf5                                2.1.0            nompi_h87a9417_105       conda-forge
hf-xet                              1.6.0            pypi_0                   pypi
hpack                               4.1.0            pyhd8ed1ab_0             conda-forge
httpcore                            1.0.9            pyh29332c3_0             conda-forge
httpx                               0.28.1           pyhd8ed1ab_0             conda-forge
huggingface-hub                     1.29.0           pypi_0                   pypi
hyperframe                          6.1.0            pyhd8ed1ab_0             conda-forge
icu                                 78.3             h33c6efd_0               conda-forge
idna                                3.17             pyhcf101f3_0             conda-forge
imagecodecs                         2026.6.6         py313h0cee291_0          conda-forge
imageio                             2.37.0           pyhfb79c49_0             conda-forge
immutabledict                       4.3.1            pypi_0                   pypi
importlib-metadata                  9.0.0            pyhcf101f3_0             conda-forge
importlib_resources                 7.1.0            pyhd8ed1ab_0             conda-forge
iniconfig                           2.3.0            pypi_0                   pypi
ipykernel                           7.2.0            pyha191276_1             conda-forge
ipympl                              0.10.0           pyhcf101f3_0             conda-forge
ipython                             9.14.1           pyh53cf698_0             conda-forge
ipython_genutils                    0.2.0            pyhd8ed1ab_2             conda-forge
ipython_pygments_lexers             1.1.1            pyhd8ed1ab_0             conda-forge
ipywidgets                          8.1.8            pyhd8ed1ab_0             conda-forge
isoduration                         20.11.0          pyhd8ed1ab_1             conda-forge
jedi                                0.19.2           pyhd8ed1ab_1             conda-forge
jinja2                              3.1.6            pyhcf101f3_1             conda-forge
joblib                              1.5.3            pyhd8ed1ab_0             conda-forge
json5                               0.14.0           pyhd8ed1ab_0             conda-forge
jsonpatch                           1.33             pyhd8ed1ab_1             conda-forge
jsonpointer                         3.1.1            pyhcf101f3_0             conda-forge
jsonschema                          4.26.0           pyhcf101f3_0             conda-forge
jsonschema-specifications           2025.9.1         pyhcf101f3_0             conda-forge
jsonschema-with-format-nongpl       4.26.0           hcf101f3_0               conda-forge
jupyter-lsp                         2.3.1            pyhcf101f3_0             conda-forge
jupyter-pluto-proxy                 0.1.2            pyhd8ed1ab_0             conda-forge
jupyter-resource-usage              1.3.0            pypi_0                   pypi
jupyter-server                      2.14.2           pypi_0                   pypi
jupyter-server-proxy                4.5.0            pyhcf101f3_1             conda-forge
jupyter-telemetry                   0.1.0            pypi_0                   pypi
jupyter_client                      8.9.0            pyhcf101f3_0             conda-forge
jupyter_core                        5.9.1            pyhc90fa1f_0             conda-forge
jupyter_events                      0.12.1           pyhcf101f3_0             conda-forge
jupyter_server_terminals            0.5.4            pyhcf101f3_0             conda-forge
jupyterhub                          4.1.5            pypi_0                   pypi
jupyterhub-singleuser               5.4.6            hf97e4f3_0               conda-forge
jupyterlab                          4.2.4            pypi_0                   pypi
jupyterlab-fasta                    3.3.0            pypi_0                   pypi
jupyterlab-geojson                  3.4.0            pypi_0                   pypi
jupyterlab-git                      0.53.0           pyh118db6a_0             conda-forge
jupyterlab-git-core                 0.53.0           pyhcf101f3_0             conda-forge
jupyterlab-latex                    4.4.0            pypi_0                   pypi
jupyterlab-mathjax3                 4.3.0            pypi_0                   pypi
jupyterlab-rise                     0.43.1           pypi_0                   pypi
jupyterlab_pygments                 0.3.0            pyhd8ed1ab_2             conda-forge
jupyterlab_server                   2.28.0           pyhcf101f3_0             conda-forge
jupyterlab_widgets                  3.0.16           pyhcf101f3_1             conda-forge
jxrlib                              1.1              hd590300_3               conda-forge
keras                               3.15.1           pypi_0                   pypi
kernel-headers_linux-64             6.12.0           he073ed8_6               conda-forge
keyutils                            1.6.3            hb9d3cd8_0               conda-forge
kiwisolver                          1.5.0            py313hc8edb43_0          conda-forge
krb5                                1.22.2           ha1258a1_0               conda-forge
lark                                1.3.1            pyhd8ed1ab_0             conda-forge
lazy-loader                         0.5              pyhd8ed1ab_0             conda-forge
lcms2                               2.19.1           h0c24ade_1               conda-forge
ld_impl_linux-64                    2.45.1           default_hbd61a6d_102     conda-forge
lerc                                4.1.0            hdb68285_0               conda-forge
libabseil                           20260107.1       cxx17_h7b12aa8_0         conda-forge
libaec                              1.1.5            h088129d_0               conda-forge
libarchive                          3.8.7            gpl_hc2c16d8_101         conda-forge
libarrow                            24.0.0           h61d77b5_4_cpu           conda-forge
libarrow-acero                      24.0.0           h635bf11_4_cpu           conda-forge
libarrow-compute                    24.0.0           h53684a4_4_cpu           conda-forge
libarrow-dataset                    24.0.0           h635bf11_4_cpu           conda-forge
libarrow-substrait                  24.0.0           hb4dd7c2_4_cpu           conda-forge
libavif16                           1.4.2            hf998032_1               conda-forge
libblas                             3.11.0           8_h4a7cf45_openblas      conda-forge
libbrotlicommon                     1.2.0            hb03c661_1               conda-forge
libbrotlidec                        1.2.0            hb03c661_1               conda-forge
libbrotlienc                        1.2.0            hb03c661_1               conda-forge
libcblas                            3.11.0           8_h0358290_openblas      conda-forge
libclang                            18.1.1           pypi_0                   pypi
libcrc32c                           1.1.2            h9c3ff4c_0               conda-forge
libcurl                             8.20.0           hcf29cc6_0               conda-forge
libdeflate                          1.25             h17f619e_0               conda-forge
libedit                             3.1.20250104     pl5321h7949ede_0         conda-forge
libev                               4.33             hd590300_2               conda-forge
libevent                            2.1.12           hf998b51_1               conda-forge
libexpat                            2.8.1            hecca717_0               conda-forge
libffi                              3.5.2            h3435931_0               conda-forge
libfreetype                         2.14.3           ha770c72_0               conda-forge
libfreetype6                        2.14.3           h73754d4_0               conda-forge
libgcc                              15.2.0           he0feb66_19              conda-forge
libgcc-devel_linux-64               15.2.0           hcc6f6b0_119             conda-forge
libgcc-ng                           15.2.0           h69a702a_19              conda-forge
libgfortran                         15.2.0           h69a702a_19              conda-forge
libgfortran-ng                      15.2.0           h69a702a_19              conda-forge
libgfortran5                        15.2.0           h68bc16d_19              conda-forge
libgit2                             1.9.4            hc20babb_0               conda-forge
libglib                             2.88.1           h0d30a3d_2               conda-forge
libgomp                             15.2.0           he0feb66_19              conda-forge
libgoogle-cloud                     3.5.0            h8d2ee43_1               conda-forge
libgoogle-cloud-storage             3.5.0            hdbdcf42_1               conda-forge
libgrpc                             1.78.1           h1d1128b_0               conda-forge
libhwy                              1.4.0            h10be129_0               conda-forge
libiconv                            1.18             h3b78370_2               conda-forge
libjpeg-turbo                       3.1.4.1          hb03c661_0               conda-forge
libjxl                              0.11.2           h174a0a3_1               conda-forge
liblapack                           3.11.0           8_h47877c9_openblas      conda-forge
liblapacke                          3.11.0           8_h6ae95b6_openblas      conda-forge
liblzma                             5.8.3            hb03c661_0               conda-forge
libmamba                            2.8.0            hd28c85e_0               conda-forge
libmamba-spdlog                     2.8.0            h0df5795_0               conda-forge
libmambapy                          2.8.0            py313h6011820_0          conda-forge
libmpdec                            4.0.0            hb03c661_1               conda-forge
libmsgpack-c                        6.1.0            h54a6638_6               conda-forge
libnghttp2                          1.68.1           h877daf1_0               conda-forge
libopenblas                         0.3.33           pthreads_h94d23a6_0      conda-forge
libopentelemetry-cpp                1.27.0           h9692893_0               conda-forge
libopentelemetry-cpp-headers        1.27.0           ha770c72_0               conda-forge
libparquet                          24.0.0           h7376487_4_cpu           conda-forge
libpng                              1.6.58           h421ea60_0               conda-forge
libprotobuf                         6.33.5           h6eeba95_1               conda-forge
libre2-11                           2025.11.05       h0dc7533_1               conda-forge
libsanitizer                        15.2.0           h90f66d4_19              conda-forge
libsodium                           1.0.22           h280c20c_1               conda-forge
libsolv                             0.7.39           h9463b59_0               conda-forge
libsqlite                           3.53.2           h0c1763c_0               conda-forge
libssh2                             1.11.1           hcf80075_0               conda-forge
libstdcxx                           15.2.0           h934c35e_19              conda-forge
libstdcxx-devel_linux-64            15.2.0           hd446a21_119             conda-forge
libstdcxx-ng                        15.2.0           hdf11a46_19              conda-forge
libthrift                           0.22.0           h7d032f7_2               conda-forge
libtiff                             4.7.1            h9d88235_1               conda-forge
libutf8proc                         2.11.3           hfe17d71_0               conda-forge
libuuid                             2.42.1           h5347b49_0               conda-forge
libuv                               1.52.1           h280c20c_0               conda-forge
libwebp-base                        1.6.0            hd42ef1d_0               conda-forge
libxcb                              1.17.0           h8a09558_0               conda-forge
libxml2                             2.15.3           h49c6c72_0               conda-forge
libxml2-16                          2.15.3           hca6bf5a_0               conda-forge
libzlib                             1.3.2            h25fd6f3_2               conda-forge
libzopfli                           1.0.3            h9c3ff4c_0               conda-forge
llvmlite                            0.47.0           py313hdd307be_1          conda-forge
locket                              1.0.0            pyhd8ed1ab_0             conda-forge
lz4                                 4.4.5            py313h28739b2_1          conda-forge
lz4-c                               1.10.0           h5888daf_1               conda-forge
lzo                                 2.10             h280c20c_1002            conda-forge
make                                4.4.1            hb9d3cd8_2               conda-forge
mako                                1.3.12           pyhcf101f3_0             conda-forge
mamba                               2.8.0            h9bc7669_0               conda-forge
markdown                            3.10.3           pypi_0                   pypi
markdown-it-py                      4.2.0            pypi_0                   pypi
markupsafe                          3.0.3            py313h3dea7bd_1          conda-forge
matplotlib-base                     3.10.9           py313h683a580_0          conda-forge
matplotlib-inline                   0.2.2            pyhd8ed1ab_0             conda-forge
mdurl                               0.1.2            pypi_0                   pypi
menuinst                            2.4.2            py313h78bf25f_0          conda-forge
mistune                             3.2.1            pyhcf101f3_0             conda-forge
ml-dtypes                           0.6.0            pypi_0                   pypi
mock                                5.2.0            pypi_0                   pypi
mpc                                 1.4.0            he0a73b1_0               conda-forge
mpfr                                4.2.2            he0a73b1_0               conda-forge
mpmath                              1.3.0            pypi_0                   pypi
msgpack-python                      1.1.2            py313h7037e92_1          conda-forge
multidict                           6.7.1            py313h3dea7bd_0          conda-forge
multiprocess                        0.70.19          pypi_0                   pypi
munkres                             1.1.4            pyhd8ed1ab_1             conda-forge
namex                               0.1.0            pypi_0                   pypi
narwhals                            2.22.1           pyhcf101f3_0             conda-forge
nbclassic                           1.1.0            pypi_0                   pypi
nbclient                            0.11.0           pyhd8ed1ab_0             conda-forge
nbconvert                           7.16.4           pypi_0                   pypi
nbdime                              4.0.4            pyhcf101f3_0             conda-forge
nbformat                            5.10.4           pyhd8ed1ab_1             conda-forge
nbgitpuller                         1.3.0            pypi_0                   pypi
nbgrader                            0.9.3            pypi_0                   pypi
ncurses                             6.6              hdb14827_0               conda-forge
nest-asyncio                        1.6.0            pyhd8ed1ab_1             conda-forge
networkx                            3.6.1            pyhcf101f3_0             conda-forge
nlohmann_json                       3.12.0           h54a6638_1               conda-forge
nlohmann_json-abi                   3.12.0           h0f90c79_1               conda-forge
nltk                                3.10.3           pypi_0                   pypi
nomkl                               1.0              h5ca1d4c_0               conda-forge
nose                                1.3.7            pypi_0                   pypi
notebook                            7.2.1            pypi_0                   pypi
notebook-shim                       0.2.4            pyhd8ed1ab_1             conda-forge
numba                               0.65.1           py313h5dce7c4_1          conda-forge
numexpr                             2.14.1           py313h24ae7f9_102        conda-forge
numpy                               2.4.6            py313hf6604e3_0          conda-forge
nvidia-cublas-cu12                  12.6.4.1         pypi_0                   pypi
nvidia-cuda-cupti-cu12              12.6.80          pypi_0                   pypi
nvidia-cuda-nvcc-cu12               12.9.86          pypi_0                   pypi
nvidia-cuda-nvrtc-cu12              12.6.77          pypi_0                   pypi
nvidia-cuda-runtime-cu12            12.6.77          pypi_0                   pypi
nvidia-cudnn-cu12                   9.5.1.17         pypi_0                   pypi
nvidia-cufft-cu12                   11.3.0.4         pypi_0                   pypi
nvidia-curand-cu12                  10.3.7.77        pypi_0                   pypi
nvidia-cusolver-cu12                11.7.1.2         pypi_0                   pypi
nvidia-cusparse-cu12                12.5.4.2         pypi_0                   pypi
nvidia-cusparselt-cu12              0.6.3            pypi_0                   pypi
nvidia-nccl-cu12                    2.21.5           pypi_0                   pypi
nvidia-nvjitlink-cu12               12.6.85          pypi_0                   pypi
nvidia-nvtx-cu12                    12.6.77          pypi_0                   pypi
oauthlib                            3.3.1            pyhd8ed1ab_0             conda-forge
openblas                            0.3.33           pthreads_h6ec200e_0      conda-forge
opencv-contrib-python-headless      5.0.0.93         pypi_0                   pypi
opencv-python                       5.0.0.93         pypi_0                   pypi
openjpeg                            2.5.4            h55fea9a_0               conda-forge
openjph                             0.27.4           h8d634f6_0               conda-forge
openpyxl                            3.1.5            py313ha4be090_3          conda-forge
openssl                             3.6.2            h35e630c_0               conda-forge
opt-einsum                          3.4.0            pypi_0                   pypi
optree                              0.20.0           pypi_0                   pypi
orc                                 2.3.0            h21090e2_0               conda-forge
overrides                           7.7.0            pyhd8ed1ab_1             conda-forge
packaging                           26.2             pyhc364b38_0             conda-forge
pamela                              1.2.0            pyhd8ed1ab_1             conda-forge
pandas                              3.0.3            py313hbfd7664_0          conda-forge
pandoc                              3.10             ha770c72_0               conda-forge
pandocfilters                       1.5.0            pyhd8ed1ab_0             conda-forge
pango                               1.56.4           hda50119_1               conda-forge
parso                               0.8.7            pyhcf101f3_0             conda-forge
partd                               1.4.2            pyhd8ed1ab_0             conda-forge
patsy                               1.0.2            pyhcf101f3_0             conda-forge
pcre2                               10.47            haa7fec5_0               conda-forge
pexpect                             4.9.0            pyhd8ed1ab_1             conda-forge
pillow                              12.2.0           py313h80991f8_0          conda-forge
pip                                 26.1.2           pyh145f28c_0             conda-forge
pixman                              0.46.4           h54a6638_1               conda-forge
platformdirs                        4.10.0           pyhcf101f3_0             conda-forge
plotly                              7.0.0            pypi_0                   pypi
pluggy                              1.6.0            pyhf9edf01_1             conda-forge
prometheus-cpp                      1.3.0            ha5d0236_0               conda-forge
prometheus_client                   0.25.0           pyhd8ed1ab_0             conda-forge
promise                             2.3              pypi_0                   pypi
prompt-toolkit                      3.0.52           pyha770c72_0             conda-forge
propcache                           0.5.2            py313h3dea7bd_0          conda-forge
protobuf                            7.36.0           pypi_0                   pypi
psutil                              7.2.2            py313h54dd161_0          conda-forge
pthread-stubs                       0.4              hb9d3cd8_1002            conda-forge
ptyprocess                          0.7.0            pyhd8ed1ab_1             conda-forge
pure_eval                           0.2.3            pyhd8ed1ab_1             conda-forge
py-cpuinfo                          9.0.0            pyhd8ed1ab_1             conda-forge
py-rattler                          0.23.2           py310h70157a2_1          conda-forge
pyarrow                             24.0.0           py313h78bf25f_0          conda-forge
pyarrow-core                        24.0.0           py313h98bfbea_0_cpu      conda-forge
pybind11-abi                        11               hc364b38_1               conda-forge
pycocotools                         2.0.11           pypi_0                   pypi
pycosat                             0.6.6            py313h07c4f96_3          conda-forge
pycparser                           3.0              pyhcf101f3_0             conda-forge
pydantic                            2.13.4           pyhcf101f3_0             conda-forge
pydantic-core                       2.46.4           py313h843e2db_0          conda-forge
pygments                            2.20.0           pyhd8ed1ab_0             conda-forge
pyjwt                               2.13.0           pyhcf101f3_0             conda-forge
pynndescent                         0.6.0            pypi_0                   pypi
pyparsing                           3.3.2            pyhcf101f3_0             conda-forge
pyproject_hooks                     1.2.0            pyhd8ed1ab_1             conda-forge
pyqt5                               5.15.11          pypi_0                   pypi
pyqt5-qt5                           5.15.19          pypi_0                   pypi
pyqt5-sip                           12.19.0          pypi_0                   pypi
pysocks                             1.7.1            pyha55dd90_7             conda-forge
pytables                            3.11.1           py313h2669098_3          conda-forge
pytest                              9.1.1            pypi_0                   pypi
python                              3.13.13          h6add32d_100_cp313       conda-forge
python-build                        1.5.0            pyhc364b38_0             conda-forge
python-dateutil                     2.9.0.post0      pyhe01879c_2             conda-forge
python-fastjsonschema               2.21.2           pyhe01879c_0             conda-forge
python-gil                          3.13.13          h4df99d1_100             conda-forge
python-installer                    1.0.1            pyh332efcf_0             conda-forge
python-json-logger                  3.2.1            pyh332efcf_0             conda-forge
python-tzdata                       2026.2           pyhd8ed1ab_0             conda-forge
python_abi                          3.13             8_cp313                  conda-forge
pyyaml                              6.0.3            py313h3dea7bd_1          conda-forge
pyzmq                               27.1.0           py312hda471dd_3          conda-forge
qhull                               2020.2           h434a139_5               conda-forge
r-askpass                           1.2.1            r45h54b55ab_1            conda-forge
r-assertthat                        0.2.1            r45hc72bb7e_6            conda-forge
r-backports                         1.5.1            r45h54b55ab_0            conda-forge
r-base                              4.5.3            h15dba0b_1               conda-forge
r-base64enc                         0.1_6            r45h54b55ab_0            conda-forge
r-bit                               4.6.0            r45h54b55ab_1            conda-forge
r-bit64                             4.8.2            r45h54b55ab_0            conda-forge
r-bitops                            1.0_9            r45h54b55ab_1            conda-forge
r-blob                              1.3.0            r45hc72bb7e_0            conda-forge
r-brew                              1.0_10           r45hc72bb7e_2            conda-forge
r-brio                              1.1.5            r45h54b55ab_2            conda-forge
r-broom                             1.0.13           r45hc72bb7e_0            conda-forge
r-bslib                             0.11.0           r45hc72bb7e_0            conda-forge
r-cachem                            1.1.0            r45h54b55ab_2            conda-forge
r-callr                             3.7.6            r45hc72bb7e_2            conda-forge
r-caret                             7.0_1            r45h54b55ab_0            conda-forge
r-cellranger                        1.1.0            r45hc72bb7e_1008         conda-forge
r-class                             7.3_23           r45h54b55ab_1            conda-forge
r-cli                               3.6.6            r45h3697838_0            conda-forge
r-cliapp                            0.1.2            r45hc72bb7e_2            conda-forge
r-clipr                             0.8.1            r45hc72bb7e_0            conda-forge
r-clock                             0.7.4            r45h3697838_0            conda-forge
r-codetools                         0.2_20           r45hc72bb7e_2            conda-forge
r-colorspace                        2.1_2            r45h54b55ab_0            conda-forge
r-commonmark                        2.0.0            r45h54b55ab_1            conda-forge
r-conflicted                        1.2.0            r45h785f33e_3            conda-forge
r-cpp11                             0.5.5            r45h785f33e_0            conda-forge
r-crayon                            1.5.3            r45hc72bb7e_2            conda-forge
r-credentials                       2.0.3            r45hc72bb7e_1            conda-forge
r-curl                              7.1.0            r45h10955f1_0            conda-forge
r-data.table                        1.17.8           r45h1c8cec4_1            conda-forge
r-dbi                               1.3.0            r45hc72bb7e_0            conda-forge
r-dbplyr                            2.5.2            r45hc72bb7e_0            conda-forge
r-desc                              1.4.3            r45hc72bb7e_2            conda-forge
r-devtools                          2.5.2            r45hc72bb7e_0            conda-forge
r-diagram                           1.6.5            r45ha770c72_4            conda-forge
r-dials                             1.4.3            r45hc72bb7e_0            conda-forge
r-dicedesign                        1.10             r45h54b55ab_2            conda-forge
r-diffobj                           0.3.6            r45h54b55ab_1            conda-forge
r-digest                            0.6.39           r45h3697838_0            conda-forge
r-downlit                           0.4.5            r45hc72bb7e_0            conda-forge
r-dplyr                             1.2.1            r45h3697838_0            conda-forge
r-dtplyr                            1.3.3            r45hc72bb7e_0            conda-forge
r-e1071                             1.7_17           r45h3697838_0            conda-forge
r-ellipsis                          0.3.3            r45h54b55ab_0            conda-forge
r-evaluate                          1.0.5            r45hc72bb7e_1            conda-forge
r-fansi                             1.0.7            r45h54b55ab_0            conda-forge
r-farver                            2.1.2            r45h3697838_2            conda-forge
r-fastmap                           1.2.0            r45h3697838_2            conda-forge
r-filelock                          1.0.3            r45h54b55ab_2            conda-forge
r-fontawesome                       0.5.3            r45hc72bb7e_1            conda-forge
r-forcats                           1.0.1            r45hc72bb7e_0            conda-forge
r-foreach                           1.5.2            r45hc72bb7e_4            conda-forge
r-forecast                          9.0.2            r45hf1899b2_0            conda-forge
r-fracdiff                          1.5_4            r45h7b2432b_0            conda-forge
r-fs                                2.1.0            r45h3697838_0            conda-forge
r-furrr                             0.4.0            r45hc72bb7e_0            conda-forge
r-future                            1.70.0           r45hc72bb7e_0            conda-forge
r-future.apply                      1.20.2           r45hc72bb7e_0            conda-forge
r-gargle                            1.6.1            r45h785f33e_0            conda-forge
r-generics                          0.1.4            r45hc72bb7e_1            conda-forge
r-gert                              2.3.1            r45h5e22a44_0            conda-forge
r-ggplot2                           4.0.3            r45h785f33e_0            conda-forge
r-gh                                1.6.0            r45hc72bb7e_0            conda-forge
r-gitcreds                          0.1.2            r45hc72bb7e_4            conda-forge
r-globals                           0.19.1           r45hc72bb7e_0            conda-forge
r-glue                              1.8.1            r45h54b55ab_0            conda-forge
r-googledrive                       2.1.2            r45hc72bb7e_1            conda-forge
r-googlesheets4                     1.1.2            r45h785f33e_1            conda-forge
r-gower                             1.0.2            r45h54b55ab_0            conda-forge
r-gpfit                             1.0_9            r45hc72bb7e_1            conda-forge
r-gtable                            0.3.6            r45hc72bb7e_1            conda-forge
r-hardhat                           1.4.3            r45hc72bb7e_0            conda-forge
r-haven                             2.5.5            r45h6d565e7_1            conda-forge
r-hexbin                            1.28.5           r45heaba542_1            conda-forge
r-highr                             0.12             r45hc72bb7e_0            conda-forge
r-hms                               1.1.4            r45hc72bb7e_0            conda-forge
r-htmltools                         0.5.9            r45h3697838_0            conda-forge
r-htmlwidgets                       1.6.4            r45h785f33e_4            conda-forge
r-httpuv                            1.6.17           r45h6d565e7_0            conda-forge
r-httr                              1.4.8            r45hc72bb7e_0            conda-forge
r-httr2                             1.2.2            r45hc72bb7e_0            conda-forge
r-ids                               1.0.1            r45hc72bb7e_5            conda-forge
r-infer                             1.1.0            r45hc72bb7e_0            conda-forge
r-ini                               0.3.1            r45hc72bb7e_1007         conda-forge
r-ipred                             0.9_15           r45h54b55ab_2            conda-forge
r-irdisplay                         1.1              r45hd8ed1ab_4            conda-forge
r-irkernel                          1.3.2            r45h785f33e_3            conda-forge
r-isoband                           0.3.0            r45h3697838_0            conda-forge
r-iterators                         1.0.14           r45hc72bb7e_4            conda-forge
r-jquerylib                         0.1.4            r45hc72bb7e_4            conda-forge
r-jsonlite                          2.0.0            r45h54b55ab_1            conda-forge
r-kernsmooth                        2.23_26          r45ha0a88a1_1            conda-forge
r-knitr                             1.51             r45hc72bb7e_0            conda-forge
r-labeling                          0.4.3            r45hc72bb7e_2            conda-forge
r-later                             1.4.8            r45h3697838_0            conda-forge
r-lattice                           0.22_9           r45h54b55ab_0            conda-forge
r-lava                              1.9.1            r45hc72bb7e_0            conda-forge
r-lhs                               1.3.0            r45h3697838_0            conda-forge
r-lifecycle                         1.0.5            r45hc72bb7e_0            conda-forge
r-listenv                           0.10.1           r45hc72bb7e_0            conda-forge
r-lmtest                            0.9_40           r45heaba542_4            conda-forge
r-lpsolve                           5.6.23           r45h54b55ab_1            conda-forge
r-lubridate                         1.9.5            r45h54b55ab_0            conda-forge
r-magrittr                          2.0.5            r45h54b55ab_0            conda-forge
r-mass                              7.3_65           r45h54b55ab_0            conda-forge
r-matrix                            1.7_5            r45h0e4624f_0            conda-forge
r-memoise                           2.0.1            r45hc72bb7e_4            conda-forge
r-mime                              0.13             r45h54b55ab_1            conda-forge
r-miniui                            0.1.2            r45hc72bb7e_1            conda-forge
r-modeldata                         1.5.1            r45hc72bb7e_1            conda-forge
r-modelenv                          0.2.0            r45hc72bb7e_1            conda-forge
r-modelmetrics                      1.2.2.2          r45h3697838_5            conda-forge
r-modelr                            0.1.11           r45hc72bb7e_3            conda-forge
r-munsell                           0.5.1            r45hc72bb7e_2            conda-forge
r-nlme                              3.1_169          r45heaba542_0            conda-forge
r-nnet                              7.3_20           r45h54b55ab_1            conda-forge
r-numderiv                          2016.8_1.1       r45hc72bb7e_7            conda-forge
r-nycflights13                      1.0.2            r45h785f33e_5            conda-forge
r-openssl                           2.4.1            r45h68c19f5_0            conda-forge
r-otel                              0.2.0            r45hc72bb7e_1            conda-forge
r-pak                               0.10.0           r45hc72bb7e_0            conda-forge
r-parallelly                        1.47.0           r45h54b55ab_0            conda-forge
r-parsnip                           1.6.0            r45hc72bb7e_0            conda-forge
r-patchwork                         1.3.2            r45hc72bb7e_1            conda-forge
r-pbdzmq                            0.3_14           r45hded8526_1            conda-forge
r-pillar                            1.11.1           r45hc72bb7e_0            conda-forge
r-pkgbuild                          1.4.8            r45hc72bb7e_1            conda-forge
r-pkgcache                          2.2.4            r45hc72bb7e_1            conda-forge
r-pkgconfig                         2.0.3            r45hc72bb7e_5            conda-forge
r-pkgdown                           2.2.0            r45hc72bb7e_0            conda-forge
r-pkgload                           1.5.2            r45hc72bb7e_0            conda-forge
r-plogr                             0.2.0            r45hc72bb7e_1007         conda-forge
r-plyr                              1.8.9            r45h3697838_3            conda-forge
r-praise                            1.0.0            r45hc72bb7e_1009         conda-forge
r-prettycode                        1.1.0            r45hc72bb7e_5            conda-forge
r-prettyunits                       1.2.0            r45hc72bb7e_2            conda-forge
r-proc                              1.19.0.1         r45h3697838_1            conda-forge
r-processx                          3.9.0            r45h54b55ab_0            conda-forge
r-prodlim                           2026.03.11       r45h3697838_0            conda-forge
r-profvis                           0.4.0            r45h54b55ab_1            conda-forge
r-progress                          1.2.3            r45hc72bb7e_2            conda-forge
r-progressr                         0.19.0           r45hc72bb7e_0            conda-forge
r-promises                          1.5.0            r45hc72bb7e_1            conda-forge
r-proxy                             0.4_29           r45h54b55ab_0            conda-forge
r-ps                                1.9.3            r45h54b55ab_0            conda-forge
r-purrr                             1.2.2            r45h54b55ab_0            conda-forge
r-quadprog                          1.5_8            r45ha0a88a1_7            conda-forge
r-quantmod                          0.4.28           r45hc72bb7e_1            conda-forge
r-r6                                2.6.1            r45hc72bb7e_1            conda-forge
r-ragg                              1.5.2            r45h9f1dc4d_0            conda-forge
r-randomforest                      4.7_1.2          r45heaba542_1            conda-forge
r-rappdirs                          0.3.4            r45h54b55ab_0            conda-forge
r-rcmdcheck                         1.4.0            r45h785f33e_4            conda-forge
r-rcolorbrewer                      1.1_3            r45h785f33e_4            conda-forge
r-rcpp                              1.1.1_1.1        r45h3697838_0            conda-forge
r-rcpparmadillo                     15.2.7_1         r45h3704496_0            conda-forge
r-rcurl                             1.98_1.19        r45h46721d4_0            conda-forge
r-readr                             2.2.0            r45h3697838_0            conda-forge
r-readxl                            1.5.0            r45h10e25cc_0            conda-forge
r-recipes                           1.3.3            r45hc72bb7e_0            conda-forge
r-rematch                           2.0.0            r45hc72bb7e_2            conda-forge
r-rematch2                          2.1.2            r45hc72bb7e_5            conda-forge
r-repr                              1.1.7            r45h785f33e_2            conda-forge
r-reprex                            2.1.1            r45hc72bb7e_2            conda-forge
r-reshape2                          1.4.5            r45h3697838_0            conda-forge
r-rlang                             1.2.0            r45h3697838_0            conda-forge
r-rmarkdown                         2.31             r45hc72bb7e_0            conda-forge
r-rodbc                             1.3_26.1         r45h54b55ab_0            conda-forge
r-roxygen2                          7.3.3            r45h3697838_1            conda-forge
r-rpart                             4.1.27           r45h54b55ab_0            conda-forge
r-rprojroot                         2.1.1            r45hc72bb7e_1            conda-forge
r-rsample                           1.3.2            r45hc72bb7e_0            conda-forge
r-rsqlite                           3.53.1           r45h3697838_0            conda-forge
r-rstudioapi                        0.18.0           r45hc72bb7e_0            conda-forge
r-rversions                         3.0.0            r45hc72bb7e_0            conda-forge
r-rvest                             1.0.5            r45hc72bb7e_1            conda-forge
r-s7                                0.2.2            r45h54b55ab_0            conda-forge
r-sass                              0.4.10           r45h3697838_1            conda-forge
r-scales                            1.4.0            r45hc72bb7e_1            conda-forge
r-selectr                           0.5_1            r45hc72bb7e_0            conda-forge
r-sessioninfo                       1.2.4            r45hc72bb7e_0            conda-forge
r-sfd                               0.1.0            r45hc72bb7e_2            conda-forge
r-shape                             1.4.6.1          r45ha770c72_2            conda-forge
r-shiny                             1.13.0           r45h785f33e_0            conda-forge
r-slider                            0.3.3            r45h3697838_0            conda-forge
r-sourcetools                       0.1.7_2          r45h3697838_0            conda-forge
r-sparsevctrs                       0.3.6            r45h54b55ab_0            conda-forge
r-squarem                           2026.1           r45hc72bb7e_0            conda-forge
r-stringi                           1.8.7            r45h3d52c89_2            conda-forge
r-stringr                           1.6.0            r45h785f33e_0            conda-forge
r-survival                          3.8_6            r45h54b55ab_0            conda-forge
r-sys                               3.4.3            r45h54b55ab_1            conda-forge
r-systemfonts                       1.3.2            r45h74f4acd_0            conda-forge
r-tailor                            0.1.0            r45hc72bb7e_1            conda-forge
r-testthat                          3.3.2            r45h3697838_0            conda-forge
r-textshaping                       1.0.5            r45h74f4acd_0            conda-forge
r-tibble                            3.3.1            r45h54b55ab_0            conda-forge
r-tidymodels                        1.4.1            r45h785f33e_1            conda-forge
r-tidyr                             1.3.2            r45h3697838_0            conda-forge
r-tidyselect                        1.2.1            r45hc72bb7e_2            conda-forge
r-tidyverse                         2.0.0            r45h785f33e_3            conda-forge
r-timechange                        0.4.0            r45h3697838_0            conda-forge
r-timedate                          4052.112         r45hc72bb7e_0            conda-forge
r-tinytex                           0.59             r45hc72bb7e_0            conda-forge
r-tseries                           0.10_61          r45ha0a88a1_0            conda-forge
r-ttr                               0.24.4           r45h54b55ab_2            conda-forge
r-tune                              2.0.1            r45hc72bb7e_0            conda-forge
r-tzdb                              0.5.0            r45h3697838_2            conda-forge
r-urca                              1.3_4            r45heaba542_2            conda-forge
r-urlchecker                        1.0.1            r45hc72bb7e_4            conda-forge
r-usethis                           3.2.1            r45hc72bb7e_1            conda-forge
r-utf8                              1.2.6            r45h54b55ab_1            conda-forge
r-uuid                              1.2_2            r45h54b55ab_0            conda-forge
r-vctrs                             0.7.3            r45h3697838_0            conda-forge
r-viridislite                       0.4.3            r45hc72bb7e_0            conda-forge
r-vroom                             1.7.1            r45h3697838_0            conda-forge
r-waldo                             0.6.2            r45hc72bb7e_1            conda-forge
r-warp                              0.2.3            r45h54b55ab_0            conda-forge
r-whisker                           0.4.1            r45hc72bb7e_3            conda-forge
r-withr                             3.0.2            r45hc72bb7e_1            conda-forge
r-workflows                         1.3.0            r45hc72bb7e_1            conda-forge
r-workflowsets                      1.1.1            r45h785f33e_1            conda-forge
r-xfun                              0.57             r45h3697838_0            conda-forge
r-xml2                              1.5.2            r45he78afff_0            conda-forge
r-xopen                             1.0.1            r45hc72bb7e_2            conda-forge
r-xtable                            1.8_8            r45hc72bb7e_0            conda-forge
r-xts                               0.14.2           r45h54b55ab_0            conda-forge
r-yaml                              2.3.12           r45h54b55ab_0            conda-forge
r-yardstick                         1.4.0            r45h54b55ab_0            conda-forge
r-zip                               2.3.3            r45h54b55ab_1            conda-forge
r-zoo                               1.8_15           r45h54b55ab_0            conda-forge
rapidfuzz                           3.14.5           pypi_0                   pypi
rav1e                               0.8.1            h1fbca29_0               conda-forge
re2                                 2025.11.05       h5301d42_1               conda-forge
readline                            8.3              h853b02a_0               conda-forge
referencing                         0.37.0           pyhcf101f3_0             conda-forge
regex                               2026.7.19        pypi_0                   pypi
reproc                              14.2.7.post0     hb03c661_1               conda-forge
reproc-cpp                          14.2.7.post0     hecca717_1               conda-forge
requests                            2.34.2           pyhcf101f3_0             conda-forge
rfc3339-validator                   0.1.4            pyhd8ed1ab_1             conda-forge
rfc3986-validator                   0.1.1            pyh9f0ad1d_0             conda-forge
rfc3987-syntax                      1.1.0            pyhe01879c_1             conda-forge
rich                                15.0.0           pypi_0                   pypi
rpds-py                             2026.5.1         py313hafbe609_0          conda-forge
rpy2                                3.6.7            pypi_0                   pypi
rpy2-robjects                       3.6.5            pypi_0                   pypi
ruamel.yaml                         0.18.17          py313h54dd161_2          conda-forge
ruamel.yaml.clib                    0.2.15           py313h54dd161_1          conda-forge
s2n                                 1.7.3            hc5a330e_0               conda-forge
safetensors                         0.8.0            pypi_0                   pypi
scapy                               2.7.0            pypi_0                   pypi
scikit-image                        0.26.0           np2py313hb172dc5_0       conda-forge
scikit-learn                        1.9.0            np2py313h16d504d_0       conda-forge
scipy                               1.17.1           py313h4b8bb8b_1          conda-forge
seaborn                             0.13.2           hd8ed1ab_3               conda-forge
seaborn-base                        0.13.2           pyhd8ed1ab_3             conda-forge
sed                                 4.10             h19d0853_0               conda-forge
send2trash                          2.1.0            pyha191276_1             conda-forge
setuptools                          82.0.1           pyh332efcf_0             conda-forge
shellingham                         1.5.4            pypi_0                   pypi
simdjson                            4.6.4            hb700be7_0               conda-forge
simpervisor                         1.0.0            pyhd8ed1ab_1             conda-forge
simple-parsing                      0.1.9            pypi_0                   pypi
six                                 1.17.0           pyhe01879c_1             conda-forge
smmap                               5.0.3            pyhd8ed1ab_0             conda-forge
snappy                              1.2.2            h03e3b7b_1               conda-forge
sniffio                             1.3.1            pyhd8ed1ab_2             conda-forge
sortedcontainers                    2.4.0            pyhd8ed1ab_1             conda-forge
soupsieve                           2.8.4            pyhd8ed1ab_0             conda-forge
spdlog                              1.17.0           hab81395_1               conda-forge
sqlalchemy                          2.0.50           py313h54dd161_0          conda-forge
stack_data                          0.6.3            pyhd8ed1ab_1             conda-forge
statsmodels                         0.14.6           py313h29aa505_0          conda-forge
svt-av1                             4.0.1            hecca717_0               conda-forge
sympy                               1.13.1           pypi_0                   pypi
sysroot_linux-64                    2.39             hc4b9eeb_6               conda-forge
tblib                               3.2.2            pyhcf101f3_0             conda-forge
tensorboard                         2.20.0           pypi_0                   pypi
tensorboard-data-server             0.7.2            pypi_0                   pypi
tensorflow                          2.20.0           pypi_0                   pypi
tensorflow-datasets                 4.9.10           pypi_0                   pypi
tensorflow-metadata                 1.21.0           pypi_0                   pypi
tensorrt                            10.9.0.34        pypi_0                   pypi
tensorrt-cu12                       10.9.0.34        pypi_0                   pypi
tensorrt-cu12-bindings              10.9.0.34        pypi_0                   pypi
tensorrt-cu12-libs                  10.9.0.34        pypi_0                   pypi
termcolor                           3.3.0            pypi_0                   pypi
terminado                           0.18.1           pyhc90fa1f_1             conda-forge
tf-keras                            2.20.1           pypi_0                   pypi
threadpoolctl                       3.6.0            pyhecae5ae_0             conda-forge
tifffile                            2026.6.1         pyhd8ed1ab_0             conda-forge
timeout-decorator                   0.5.0            pypi_0                   pypi
timm                                1.0.28           pypi_0                   pypi
tinycss2                            1.4.0            pyhd8ed1ab_0             conda-forge
tk                                  8.6.13           noxft_h366c992_103       conda-forge
tktable                             2.10             h5a7a40f_8               conda-forge
tokenizers                          0.23.1           pypi_0                   pypi
toml                                0.10.2           pypi_0                   pypi
tomli                               2.4.1            pyhcf101f3_0             conda-forge
toolz                               1.1.0            pyhd8ed1ab_1             conda-forge
torch                               2.6.0+cu126      pypi_0                   pypi
torchaudio                          2.6.0+cu126      pypi_0                   pypi
torchvision                         0.21.0+cu126     pypi_0                   pypi
tornado                             6.5.6            py313h07c4f96_0          conda-forge
tqdm                                4.68.1           pyh8f84b5b_0             conda-forge
traitlets                           5.15.1           pyhcf101f3_0             conda-forge
transformers                        5.16.1           pypi_0                   pypi
triton                              3.2.0            pypi_0                   pypi
truststore                          0.10.4           pyhcf101f3_0             conda-forge
typer                               0.27.1           pypi_0                   pypi
typing-extensions                   4.15.0           h396c80c_0               conda-forge
typing-inspection                   0.4.2            pyhcf101f3_2             conda-forge
typing_extensions                   4.15.0           pyhcf101f3_0             conda-forge
typing_utils                        0.1.0            pyhd8ed1ab_1             conda-forge
tzdata                              2025c            hc9c84f9_1               conda-forge
tzlocal                             5.3.1            pyh8f84b5b_0             conda-forge
umap-learn                          0.5.12           pypi_0                   pypi
unearth                             0.18.2           pyhd8ed1ab_0             conda-forge
unixodbc                            2.3.14           h69e2008_0               conda-forge
uri-template                        1.3.0            pyhd8ed1ab_1             conda-forge
urllib3                             2.7.0            pyhd8ed1ab_0             conda-forge
uv                                  0.12.6           pypi_0                   pypi
wcwidth                             0.8.0            pyhd8ed1ab_0             conda-forge
webcolors                           25.10.0          pyhd8ed1ab_0             conda-forge
webencodings                        0.5.1            pyhd8ed1ab_3             conda-forge
websocket-client                    1.9.0            pyhd8ed1ab_0             conda-forge
werkzeug                            3.1.8            pypi_0                   pypi
wheel                               0.48.0           pypi_0                   pypi
widgetsnbextension                  4.0.15           pyhd8ed1ab_0             conda-forge
wrapt                               2.3.0            pypi_0                   pypi
xlrd                                2.0.2            pyhd8ed1ab_0             conda-forge
xorg-libice                         1.1.2            hb9d3cd8_0               conda-forge
xorg-libsm                          1.2.6            he73a12e_0               conda-forge
xorg-libx11                         1.8.13           he1eb515_0               conda-forge
xorg-libxau                         1.0.12           hb03c661_1               conda-forge
xorg-libxdmcp                       1.1.5            hb03c661_1               conda-forge
xorg-libxext                        1.3.7            hb03c661_0               conda-forge
xorg-libxrender                     0.9.12           hb9d3cd8_0               conda-forge
xorg-libxt                          1.3.1            hb9d3cd8_0               conda-forge
xxhash                              4.0.1            pypi_0                   pypi
xyzservices                         2026.3.0         pyhd8ed1ab_0             conda-forge
yaml                                0.2.5            h280c20c_3               conda-forge
yaml-cpp                            0.8.0            h3f2d84a_0               conda-forge
yarl                                1.24.2           py313h3dea7bd_0          conda-forge
zeromq                              4.3.5            h09e67af_11              conda-forge
zfp                                 1.0.1            h909a3a2_5               conda-forge
zict                                3.0.0            pyhd8ed1ab_1             conda-forge
zipp                                4.1.0            pyhcf101f3_0             conda-forge
zlib                                1.3.2            h25fd6f3_2               conda-forge
zlib-ng                             2.3.3            hceb46e0_1               conda-forge
zstandard                           0.25.0           py313h54dd161_1          conda-forge
zstd                                1.5.7            hb78ec9c_6               conda-forge
```
</details>




## System Packages

<details>
<summary>Details</summary>

```

WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Listing...
7zip/now 23.01+dfsg-11 amd64 [installed,local]
adduser/now 3.137ubuntu1 all [installed,local]
apt-utils/now 2.8.3 amd64 [installed,local]
apt/now 2.8.3 amd64 [installed,local]
autoconf/now 2.71-3 all [installed,local]
automake/now 1:1.16.5-1.3ubuntu1 all [installed,local]
autotools-dev/now 20220109.1 all [installed,local]
base-files/now 13ubuntu10.4 amd64 [installed,local]
base-passwd/now 3.6.3build1 amd64 [installed,local]
bash/now 5.2.21-2ubuntu4 amd64 [installed,local]
binutils-common/now 2.42-4ubuntu2.10 amd64 [installed,local]
binutils-x86-64-linux-gnu/now 2.42-4ubuntu2.10 amd64 [installed,local]
binutils/now 2.42-4ubuntu2.10 amd64 [installed,local]
bsdutils/now 1:2.39.3-9ubuntu6.5 amd64 [installed,local]
build-essential/now 12.10ubuntu1 amd64 [installed,local]
bzip2/now 1.0.8-5.1build0.1 amd64 [installed,local]
ca-certificates/now 20240203 all [installed,local]
cm-super-minimal/now 0.3.4-17 all [installed,local]
cm-super/now 0.3.4-17 all [installed,local]
cmake-data/now 3.28.3-1build7 all [installed,local]
cmake/now 3.28.3-1build7 amd64 [installed,local]
coreutils/now 9.4-3ubuntu6.2 amd64 [installed,local]
cpp-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
cpp-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
cpp-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
cpp/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
curl/now 8.5.0-2ubuntu10.13 amd64 [installed,local]
dash/now 0.5.12-6ubuntu5 amd64 [installed,local]
debconf/now 1.5.86ubuntu1 all [installed,local]
debianutils/now 5.17build1 amd64 [installed,local]
default-libmysqlclient-dev/now 1.1.0build1 amd64 [installed,local]
diffutils/now 1:3.10-1build1 amd64 [installed,local]
dirmngr/now 2.4.4-2ubuntu17.4 amd64 [installed,local]
dpkg-dev/now 1.22.6ubuntu6.6 all [installed,local]
dpkg/now 1.22.6ubuntu6.6 amd64 [installed,local]
dvipng/now 1.15-1.1 amd64 [installed,local]
e2fsprogs/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
ffmpeg/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
findutils/now 4.9.0-5build1 amd64 [installed,local]
fontconfig-config/now 2.15.0-1.1ubuntu2 amd64 [installed,local]
fontconfig/now 2.15.0-1.1ubuntu2 amd64 [installed,local]
fonts-dejavu-core/now 2.37-8 all [installed,local]
fonts-dejavu-extra/now 2.37-8 all [installed,local]
fonts-dejavu-mono/now 2.37-8 all [installed,local]
fonts-dejavu/now 2.37-8 all [installed,local]
fonts-liberation/now 1:2.1.5-3 all [installed,local]
fonts-lmodern/now 2.005-1 all [installed,local]
fonts-urw-base35/now 20200910-8 all [installed,local]
g++-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
g++-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
g++-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
g++/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gcc-13-base/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gcc-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gcc-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gcc-14-base/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
gcc-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gcc/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gdal-data/now 3.8.4+dfsg-3ubuntu3 all [installed,local]
gdal-plugins/now 3.8.4+dfsg-3ubuntu3 amd64 [installed,local]
gfortran-13-x86-64-linux-gnu/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gfortran-13/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
gfortran-x86-64-linux-gnu/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
gfortran/now 4:13.2.0-7ubuntu1 amd64 [installed,local]
ghostscript/now 10.02.1~dfsg1-0ubuntu7.8 amd64 [installed,local]
git-man/now 1:2.43.0-1ubuntu7.3 all [installed,local]
git/now 1:2.43.0-1ubuntu7.3 amd64 [installed,local]
gnupg-utils/now 2.4.4-2ubuntu17.4 amd64 [installed,local]
gnupg/now 2.4.4-2ubuntu17.4 all [installed,local]
gpg-agent/now 2.4.4-2ubuntu17.4 amd64 [installed,local]
gpg/now 2.4.4-2ubuntu17.4 amd64 [installed,local]
gpgconf/now 2.4.4-2ubuntu17.4 amd64 [installed,local]
gpgsm/now 2.4.4-2ubuntu17.4 amd64 [installed,local]
gpgv/now 2.4.4-2ubuntu17.4 amd64 [installed,local]
grep/now 3.11-4build1 amd64 [installed,local]
gzip/now 1.12-1ubuntu3.1 amd64 [installed,local]
hdf5-helpers/now 1.10.10+repack-3.1ubuntu4 amd64 [installed,local]
hostname/now 3.23+nmu2ubuntu2 amd64 [installed,local]
htop/now 3.3.0-4build1 amd64 [installed,local]
icu-devtools/now 74.2-1ubuntu3.1 amd64 [installed,local]
init-system-helpers/now 1.66ubuntu1 all [installed,local]
jq/now 1.7.1-3ubuntu0.24.04.2 amd64 [installed,local]
keyboxd/now 2.4.4-2ubuntu17.4 amd64 [installed,local]
less/now 590-2ubuntu2.1 amd64 [installed,local]
libacl1/now 2.3.2-1build1.1 amd64 [installed,local]
libaec-dev/now 1.1.2-1build1 amd64 [installed,local]
libaec0/now 1.1.2-1build1 amd64 [installed,local]
libaom-dev/now 3.8.2-2ubuntu0.1 amd64 [installed,local]
libaom3/now 3.8.2-2ubuntu0.1 amd64 [installed,local]
libapache-pom-java/now 29-2 all [installed,local]
libapparmor1/now 4.0.1really4.0.1-0ubuntu0.24.04.7 amd64 [installed,local]
libapt-pkg6.0t64/now 2.8.3 amd64 [installed,local]
libarchive13t64/now 3.7.2-2ubuntu0.8 amd64 [installed,local]
libarmadillo-dev/now 1:12.6.7+dfsg-1build2 amd64 [installed,local]
libarmadillo12/now 1:12.6.7+dfsg-1build2 amd64 [installed,local]
libarpack2-dev/now 3.9.1-1.1build2 amd64 [installed,local]
libarpack2t64/now 3.9.1-1.1build2 amd64 [installed,local]
libasan8/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libasound2-data/now 1.2.11-1ubuntu0.2 all [installed,local]
libasound2t64/now 1.2.11-1ubuntu0.2 amd64 [installed,local]
libass9/now 1:0.17.1-2build1 amd64 [installed,local]
libassuan0/now 2.5.6-1build1 amd64 [installed,local]
libasyncns0/now 0.8-6build4 amd64 [installed,local]
libatomic1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libattr1/now 1:2.5.2-1build1.1 amd64 [installed,local]
libaudit-common/now 1:3.1.2-2.1build1.1 all [installed,local]
libaudit1/now 1:3.1.2-2.1build1.1 amd64 [installed,local]
libavahi-client3/now 0.8-13ubuntu6.2 amd64 [installed,local]
libavahi-common-data/now 0.8-13ubuntu6.2 amd64 [installed,local]
libavahi-common3/now 0.8-13ubuntu6.2 amd64 [installed,local]
libavc1394-0/now 0.5.4-5build3 amd64 [installed,local]
libavcodec60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavdevice60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavfilter9/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavformat60/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libavutil58/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libbinutils/now 2.42-4ubuntu2.10 amd64 [installed,local]
libblas-dev/now 3.12.0-3build1.1 amd64 [installed,local]
libblas3/now 3.12.0-3build1.1 amd64 [installed,local]
libblkid1/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
libblosc-dev/now 1.21.5+ds-1build1 amd64 [installed,local]
libblosc1/now 1.21.5+ds-1build1 amd64 [installed,local]
libbluray2/now 1:1.3.4-1build1 amd64 [installed,local]
libboost-dev/now 1.83.0.1ubuntu2 amd64 [installed,local]
libboost1.83-dev/now 1.83.0-2.1ubuntu3.2 amd64 [installed,local]
libbrotli1/now 1.1.0-2build2 amd64 [installed,local]
libbs2b0/now 3.1.0+dfsg-7build1 amd64 [installed,local]
libbsd0/now 0.12.1-1build1.1 amd64 [installed,local]
libbz2-1.0/now 1.0.8-5.1build0.1 amd64 [installed,local]
libc-bin/now 2.39-0ubuntu8.7 amd64 [installed,local]
libc-dev-bin/now 2.39-0ubuntu8.7 amd64 [installed,local]
libc6-dev/now 2.39-0ubuntu8.7 amd64 [installed,local]
libc6/now 2.39-0ubuntu8.7 amd64 [installed,local]
libcaca0/now 0.99.beta20-4ubuntu0.2 amd64 [installed,local]
libcairo-gobject2/now 1.18.0-3build1 amd64 [installed,local]
libcairo2/now 1.18.0-3build1 amd64 [installed,local]
libcap-ng0/now 0.8.4-2build2 amd64 [installed,local]
libcap2/now 1:2.66-5ubuntu2.4 amd64 [installed,local]
libcbor0.10/now 0.10.2-1.2ubuntu2 amd64 [installed,local]
libcc1-0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libcdio-cdda2t64/now 10.2+2.0.1-1.1build2 amd64 [installed,local]
libcdio-paranoia2t64/now 10.2+2.0.1-1.1build2 amd64 [installed,local]
libcdio19t64/now 2.1.0-4.1ubuntu1.2 amd64 [installed,local]
libcfitsio-dev/now 4.3.1-1.1build2 amd64 [installed,local]
libcfitsio10t64/now 4.3.1-1.1build2 amd64 [installed,local]
libchromaprint1/now 1.5.1-5 amd64 [installed,local]
libcjson1/now 1.7.17-1 amd64 [installed,local]
libcodec2-1.2/now 1.2.0-2build1 amd64 [installed,local]
libcom-err2/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
libcommons-logging-java/now 1.3.0-1ubuntu1 all [installed,local]
libcommons-parent-java/now 56-1 all [installed,local]
libcrypt-dev/now 1:4.4.36-4build1 amd64 [installed,local]
libcrypt1/now 1:4.4.36-4build1 amd64 [installed,local]
libctf-nobfd0/now 2.42-4ubuntu2.10 amd64 [installed,local]
libctf0/now 2.42-4ubuntu2.10 amd64 [installed,local]
libcups2t64/now 2.4.7-1.2ubuntu7.9 amd64 [installed,local]
libcurl3t64-gnutls/now 8.5.0-2ubuntu10.13 amd64 [installed,local]
libcurl4-gnutls-dev/now 8.5.0-2ubuntu10.13 amd64 [installed,local]
libcurl4t64/now 8.5.0-2ubuntu10.13 amd64 [installed,local]
libdatrie1/now 0.2.13-3build1 amd64 [installed,local]
libdav1d-dev/now 1.4.1-1build1 amd64 [installed,local]
libdav1d7/now 1.4.1-1build1 amd64 [installed,local]
libdb5.3t64/now 5.3.28+dfsg2-7 amd64 [installed,local]
libdbus-1-3/now 1.14.10-4ubuntu4.1 amd64 [installed,local]
libdc1394-25/now 2.2.6-4build1 amd64 [installed,local]
libde265-0/now 1.0.15-1ubuntu0.1 amd64 [installed,local]
libde265-dev/now 1.0.15-1ubuntu0.1 amd64 [installed,local]
libdebconfclient0/now 0.271ubuntu3 amd64 [installed,local]
libdecor-0-0/now 0.2.2-1build2 amd64 [installed,local]
libdeflate-dev/now 1.19-1build1.1 amd64 [installed,local]
libdeflate0/now 1.19-1build1.1 amd64 [installed,local]
libdpkg-perl/now 1.22.6ubuntu6.6 all [installed,local]
libdrm-amdgpu1/now 2.4.125-1ubuntu0.1~24.04.1 amd64 [installed,local]
libdrm-common/now 2.4.125-1ubuntu0.1~24.04.1 all [installed,local]
libdrm-intel1/now 2.4.125-1ubuntu0.1~24.04.1 amd64 [installed,local]
libdrm2/now 2.4.125-1ubuntu0.1~24.04.1 amd64 [installed,local]
libedit2/now 3.1-20230828-1build1 amd64 [installed,local]
libelf1t64/now 0.190-1.1ubuntu0.1 amd64 [installed,local]
liberror-perl/now 0.17029-2 all [installed,local]
libevent-core-2.1-7t64/now 2.1.12-stable-9ubuntu2 amd64 [installed,local]
libexpat1-dev/now 2.6.1-2ubuntu0.4 amd64 [installed,local]
libexpat1/now 2.6.1-2ubuntu0.4 amd64 [installed,local]
libext2fs2t64/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
libffi8/now 3.4.6-1build1 amd64 [installed,local]
libfftw3-double3/now 3.3.10-1ubuntu3 amd64 [installed,local]
libfido2-1/now 1.14.0-1build3 amd64 [installed,local]
libflac12t64/now 1.4.3+ds-2.1ubuntu2 amd64 [installed,local]
libflite1/now 2.2-6build3 amd64 [installed,local]
libfontbox-java/now 1:1.8.16-5 all [installed,local]
libfontconfig1/now 2.15.0-1.1ubuntu2 amd64 [installed,local]
libfontenc1/now 1:1.1.8-1build1 amd64 [installed,local]
libfreetype6/now 2.13.2+dfsg-1ubuntu0.1 amd64 [installed,local]
libfreexl-dev/now 2.0.0-1build2 amd64 [installed,local]
libfreexl1/now 2.0.0-1build2 amd64 [installed,local]
libfribidi0/now 1.0.13-3build1 amd64 [installed,local]
libfyba-dev/now 4.1.1-11build1 amd64 [installed,local]
libfyba0t64/now 4.1.1-11build1 amd64 [installed,local]
libgbm1/now 25.2.8-0ubuntu0.24.04.1 amd64 [installed,local]
libgcc-13-dev/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
libgcc-s1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libgcrypt20/now 1.10.3-2ubuntu0.1 amd64 [installed,local]
libgd3/now 2.3.3-9ubuntu5 amd64 [installed,local]
libgdal-dev/now 3.8.4+dfsg-3ubuntu3 amd64 [installed,local]
libgdal34t64/now 3.8.4+dfsg-3ubuntu3 amd64 [installed,local]
libgdbm-compat4t64/now 1.23-5.1build1 amd64 [installed,local]
libgdbm6t64/now 1.23-5.1build1 amd64 [installed,local]
libgdk-pixbuf-2.0-0/now 2.42.10+dfsg-3ubuntu3.3 amd64 [installed,local]
libgdk-pixbuf2.0-common/now 2.42.10+dfsg-3ubuntu3.3 all [installed,local]
libgeos-c1t64/now 3.12.1-3build1 amd64 [installed,local]
libgeos-dev/now 3.12.1-3build1 amd64 [installed,local]
libgeos3.12.1t64/now 3.12.1-3build1 amd64 [installed,local]
libgeotiff-dev/now 1.7.1-5build1 amd64 [installed,local]
libgeotiff5/now 1.7.1-5build1 amd64 [installed,local]
libgfortran-13-dev/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
libgfortran5/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libgif-dev/now 5.2.2-1ubuntu1.2 amd64 [installed,local]
libgif7/now 5.2.2-1ubuntu1.2 amd64 [installed,local]
libgit2-1.7/now 1.7.2+ds-1ubuntu3.1 amd64 [installed,local]
libgit2-dev/now 1.7.2+ds-1ubuntu3.1 amd64 [installed,local]
libgl1-mesa-dri/now 25.2.8-0ubuntu0.24.04.1 amd64 [installed,local]
libgl1/now 1.7.0-1build1 amd64 [installed,local]
libglib2.0-0t64/now 2.80.0-6ubuntu3.8 amd64 [installed,local]
libglvnd0/now 1.7.0-1build1 amd64 [installed,local]
libglx-mesa0/now 25.2.8-0ubuntu0.24.04.1 amd64 [installed,local]
libglx0/now 1.7.0-1build1 amd64 [installed,local]
libgme0/now 0.6.3-7build1 amd64 [installed,local]
libgmp10/now 2:6.3.0+dfsg-2ubuntu6.1 amd64 [installed,local]
libgnutls30t64/now 3.8.3-1.1ubuntu3.6 amd64 [installed,local]
libgomp1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libgpg-error0/now 1.47-3build2.1 amd64 [installed,local]
libgpm2/now 1.20.7-11 amd64 [installed,local]
libgprofng0/now 2.42-4ubuntu2.10 amd64 [installed,local]
libgraphite2-3/now 1.3.14-2build1 amd64 [installed,local]
libgs-common/now 10.02.1~dfsg1-0ubuntu7.8 all [installed,local]
libgs10-common/now 10.02.1~dfsg1-0ubuntu7.8 all [installed,local]
libgs10/now 10.02.1~dfsg1-0ubuntu7.8 amd64 [installed,local]
libgsm1/now 1.0.22-1build1 amd64 [installed,local]
libgssapi-krb5-2/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
libharfbuzz0b/now 8.3.0-2build2 amd64 [installed,local]
libhdf4-0-alt/now 4.2.16-4build1 amd64 [installed,local]
libhdf4-alt-dev/now 4.2.16-4build1 amd64 [installed,local]
libhdf5-103-1t64/now 1.10.10+repack-3.1ubuntu4 amd64 [installed,local]
libhdf5-cpp-103-1t64/now 1.10.10+repack-3.1ubuntu4 amd64 [installed,local]
libhdf5-dev/now 1.10.10+repack-3.1ubuntu4 amd64 [installed,local]
libhdf5-fortran-102t64/now 1.10.10+repack-3.1ubuntu4 amd64 [installed,local]
libhdf5-hl-100t64/now 1.10.10+repack-3.1ubuntu4 amd64 [installed,local]
libhdf5-hl-cpp-100t64/now 1.10.10+repack-3.1ubuntu4 amd64 [installed,local]
libhdf5-hl-fortran-100t64/now 1.10.10+repack-3.1ubuntu4 amd64 [installed,local]
libheif-dev/now 1.17.6-1ubuntu4.8 amd64 [installed,local]
libheif-plugin-aomdec/now 1.17.6-1ubuntu4.8 amd64 [installed,local]
libheif1/now 1.17.6-1ubuntu4.8 amd64 [installed,local]
libhogweed6t64/now 3.9.1-2.2build1.1 amd64 [installed,local]
libhttp-parser-dev/now 2.9.4-6build1 amd64 [installed,local]
libhttp-parser2.9/now 2.9.4-6build1 amd64 [installed,local]
libhwasan0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libhwy1t64/now 1.0.7-8.1build1 amd64 [installed,local]
libice6/now 2:1.0.10-1build3 amd64 [installed,local]
libicu-dev/now 74.2-1ubuntu3.1 amd64 [installed,local]
libicu74/now 74.2-1ubuntu3.1 amd64 [installed,local]
libidn12/now 1.42-1build1 amd64 [installed,local]
libidn2-0/now 2.3.7-2build1.1 amd64 [installed,local]
libiec61883-0/now 1.2.0-6build1 amd64 [installed,local]
libijs-0.35/now 0.35-15.1build1 amd64 [installed,local]
libisl23/now 0.26-3build1.1 amd64 [installed,local]
libitm1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libjack-jackd2-0/now 1.9.21~dfsg-3ubuntu3 amd64 [installed,local]
libjansson4/now 2.14-2build2 amd64 [installed,local]
libjbig-dev/now 2.1-6.1ubuntu2 amd64 [installed,local]
libjbig0/now 2.1-6.1ubuntu2 amd64 [installed,local]
libjbig2dec0/now 0.20-1build3 amd64 [installed,local]
libjpeg-dev/now 8c-2ubuntu11 amd64 [installed,local]
libjpeg-turbo8-dev/now 2.1.5-2ubuntu2 amd64 [installed,local]
libjpeg-turbo8/now 2.1.5-2ubuntu2 amd64 [installed,local]
libjpeg8-dev/now 8c-2ubuntu11 amd64 [installed,local]
libjpeg8/now 8c-2ubuntu11 amd64 [installed,local]
libjq1/now 1.7.1-3ubuntu0.24.04.2 amd64 [installed,local]
libjson-c-dev/now 0.17-1build1 amd64 [installed,local]
libjson-c5/now 0.17-1build1 amd64 [installed,local]
libjsoncpp25/now 1.9.5-6build1 amd64 [installed,local]
libjxl0.7/now 0.7.0-10.2ubuntu6.1 amd64 [installed,local]
libk5crypto3/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
libkeyutils1/now 1.6.3-3build1 amd64 [installed,local]
libkml-dev/now 1.3.0-12build1 amd64 [installed,local]
libkmlbase1t64/now 1.3.0-12build1 amd64 [installed,local]
libkmlconvenience1t64/now 1.3.0-12build1 amd64 [installed,local]
libkmldom1t64/now 1.3.0-12build1 amd64 [installed,local]
libkmlengine1t64/now 1.3.0-12build1 amd64 [installed,local]
libkmlregionator1t64/now 1.3.0-12build1 amd64 [installed,local]
libkmlxsd1t64/now 1.3.0-12build1 amd64 [installed,local]
libkpathsea6/now 2023.20230311.66589-9build3 amd64 [installed,local]
libkrb5-3/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
libkrb5support0/now 1.20.1-6ubuntu2.6 amd64 [installed,local]
libksba8/now 1.6.6-1build1 amd64 [installed,local]
liblapack-dev/now 3.12.0-3build1.1 amd64 [installed,local]
liblapack3/now 3.12.0-3build1.1 amd64 [installed,local]
liblcms2-2/now 2.14-2ubuntu0.1 amd64 [installed,local]
libldap2/now 2.6.10+dfsg-0ubuntu0.24.04.1 amd64 [installed,local]
liblerc-dev/now 4.0.0+ds-4ubuntu2 amd64 [installed,local]
liblerc4/now 4.0.0+ds-4ubuntu2 amd64 [installed,local]
liblilv-0-0/now 0.24.22-1build1 amd64 [installed,local]
libllvm20/now 1:20.1.2-0ubuntu1~24.04.2 amd64 [installed,local]
liblsan0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libltdl-dev/now 2.4.7-7build1 amd64 [installed,local]
libltdl7/now 2.4.7-7build1 amd64 [installed,local]
liblua5.4-0/now 5.4.6-3build2 amd64 [installed,local]
liblz4-1/now 1.9.4-1build1.1 amd64 [installed,local]
liblz4-dev/now 1.9.4-1build1.1 amd64 [installed,local]
liblzma-dev/now 5.6.1+really5.4.5-1ubuntu0.3 amd64 [installed,local]
liblzma5/now 5.6.1+really5.4.5-1ubuntu0.3 amd64 [installed,local]
libmbedcrypto7t64/now 2.28.8-1 amd64 [installed,local]
libmd0/now 1.1.0-2build1.1 amd64 [installed,local]
libminizip-dev/now 1:1.3.dfsg-3.1ubuntu2.1 amd64 [installed,local]
libminizip1t64/now 1:1.3.dfsg-3.1ubuntu2.1 amd64 [installed,local]
libmount1/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
libmp3lame0/now 3.100-6build1 amd64 [installed,local]
libmpc3/now 1.3.1-1build1.1 amd64 [installed,local]
libmpfr6/now 4.2.1-1build1.1 amd64 [installed,local]
libmpg123-0t64/now 1.32.5-1ubuntu1.1 amd64 [installed,local]
libmysofa1/now 1.3.2+dfsg-2ubuntu2 amd64 [installed,local]
libmysqlclient-dev/now 8.0.46-0ubuntu0.24.04.3 amd64 [installed,local]
libmysqlclient21/now 8.0.46-0ubuntu0.24.04.3 amd64 [installed,local]
libncursesw6/now 6.4+20240113-1ubuntu2 amd64 [installed,local]
libnetcdf-dev/now 1:4.9.2-5ubuntu4 amd64 [installed,local]
libnetcdf19t64/now 1:4.9.2-5ubuntu4 amd64 [installed,local]
libnettle8t64/now 3.9.1-2.2build1.1 amd64 [installed,local]
libnghttp2-14/now 1.59.0-1ubuntu0.3 amd64 [installed,local]
libnl-3-200/now 3.7.0-0.3build1.1 amd64 [installed,local]
libnl-genl-3-200/now 3.7.0-0.3build1.1 amd64 [installed,local]
libnorm1t64/now 1.5.9+dfsg-3.1build1 amd64 [installed,local]
libnpth0t64/now 1.6-3.1build1 amd64 [installed,local]
libnspr4/now 2:4.35-1.1build1 amd64 [installed,local]
libnss3/now 2:3.98-1ubuntu0.2 amd64 [installed,local]
libnuma1/now 2.0.18-1ubuntu0.24.04.1 amd64 [installed,local]
libodbc2/now 2.3.12-1ubuntu0.24.04.1 amd64 [installed,local]
libodbccr2/now 2.3.12-1ubuntu0.24.04.1 amd64 [installed,local]
libodbcinst2/now 2.3.12-1ubuntu0.24.04.1 amd64 [installed,local]
libogdi-dev/now 4.1.1+ds-3build1 amd64 [installed,local]
libogdi4.1/now 4.1.1+ds-3build1 amd64 [installed,local]
libogg0/now 1.3.5-3build1 amd64 [installed,local]
libonig5/now 6.9.9-1build1 amd64 [installed,local]
libopenal-data/now 1:1.23.1-4build1 all [installed,local]
libopenal1/now 1:1.23.1-4build1 amd64 [installed,local]
libopenjp2-7-dev/now 2.5.0-2ubuntu0.5 amd64 [installed,local]
libopenjp2-7/now 2.5.0-2ubuntu0.5 amd64 [installed,local]
libopenmpt0t64/now 0.7.3-1.1build3 amd64 [installed,local]
libopus0/now 1.4-1build1 amd64 [installed,local]
libp11-kit0/now 0.25.3-4ubuntu2.1 amd64 [installed,local]
libpam-modules-bin/now 1.5.3-5ubuntu5.5 amd64 [installed,local]
libpam-modules/now 1.5.3-5ubuntu5.5 amd64 [installed,local]
libpam-runtime/now 1.5.3-5ubuntu5.5 all [installed,local]
libpam0g/now 1.5.3-5ubuntu5.5 amd64 [installed,local]
libpango-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpangocairo-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpangoft2-1.0-0/now 1.52.1+ds-1build1 amd64 [installed,local]
libpaper-utils/now 1.1.29build1 amd64 [installed,local]
libpaper1/now 1.1.29build1 amd64 [installed,local]
libpciaccess0/now 0.17-3ubuntu0.24.04.2 amd64 [installed,local]
libpcre2-16-0/now 10.42-4ubuntu2.1 amd64 [installed,local]
libpcre2-32-0/now 10.42-4ubuntu2.1 amd64 [installed,local]
libpcre2-8-0/now 10.42-4ubuntu2.1 amd64 [installed,local]
libpcre2-dev/now 10.42-4ubuntu2.1 amd64 [installed,local]
libpcre2-posix3/now 10.42-4ubuntu2.1 amd64 [installed,local]
libpdfbox-java/now 1:1.8.16-5 all [installed,local]
libperl5.38t64/now 5.38.2-3.2ubuntu0.2 amd64 [installed,local]
libpgm-5.3-0t64/now 5.3.128~dfsg-2.1build1 amd64 [installed,local]
libpixman-1-0/now 0.42.2-1build1 amd64 [installed,local]
libpkgconf3/now 1.8.1-2build1 amd64 [installed,local]
libplacebo338/now 6.338.2-2build1 amd64 [installed,local]
libpng-dev/now 1.6.43-5ubuntu0.6 amd64 [installed,local]
libpng16-16t64/now 1.6.43-5ubuntu0.6 amd64 [installed,local]
libpocketsphinx3/now 0.8.0+real5prealpha+1-15ubuntu5 amd64 [installed,local]
libpoppler-dev/now 24.02.0-1ubuntu9.9 amd64 [installed,local]
libpoppler-private-dev/now 24.02.0-1ubuntu9.9 amd64 [installed,local]
libpoppler134/now 24.02.0-1ubuntu9.9 amd64 [installed,local]
libpopt0/now 1.19+dfsg-1build1 amd64 [installed,local]
libpostproc57/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libpotrace0/now 1.16-2build1 amd64 [installed,local]
libpq-dev/now 16.15-0ubuntu0.24.04.1 amd64 [installed,local]
libpq5/now 16.15-0ubuntu0.24.04.1 amd64 [installed,local]
libproc2-0/now 2:4.0.4-4ubuntu3.2 amd64 [installed,local]
libproj-dev/now 9.4.0-1build2 amd64 [installed,local]
libproj25/now 9.4.0-1build2 amd64 [installed,local]
libpsl5t64/now 0.21.2-1.1build1 amd64 [installed,local]
libptexenc1/now 2023.20230311.66589-9build3 amd64 [installed,local]
libpulse0/now 1:16.1+dfsg1-2ubuntu10.1 amd64 [installed,local]
libpython3-stdlib/now 3.12.3-0ubuntu2.1 amd64 [installed,local]
libpython3.12-minimal/now 3.12.3-1ubuntu0.16 amd64 [installed,local]
libpython3.12-stdlib/now 3.12.3-1ubuntu0.16 amd64 [installed,local]
libpython3.12t64/now 3.12.3-1ubuntu0.16 amd64 [installed,local]
libqhull-dev/now 2020.2-6build1 amd64 [installed,local]
libqhull-r8.0/now 2020.2-6build1 amd64 [installed,local]
libqhull8.0/now 2020.2-6build1 amd64 [installed,local]
libqhullcpp8.0/now 2020.2-6build1 amd64 [installed,local]
libquadmath0/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
librabbitmq4/now 0.11.0-1build2 amd64 [installed,local]
librav1e0/now 0.7.1-2 amd64 [installed,local]
libraw1394-11/now 2.1.2-2build3 amd64 [installed,local]
libreadline8t64/now 8.2-4build1 amd64 [installed,local]
librhash0/now 1.4.3-3build1 amd64 [installed,local]
librist4/now 0.2.10+dfsg-2 amd64 [installed,local]
librsvg2-2/now 2.58.0+dfsg-1build1 amd64 [installed,local]
librtmp1/now 2.4+20151223.gitfa8646d.1-2build7 amd64 [installed,local]
librttopo-dev/now 1.1.0-3build2 amd64 [installed,local]
librttopo1/now 1.1.0-3build2 amd64 [installed,local]
librubberband2/now 3.3.0+dfsg-2build1 amd64 [installed,local]
libsamplerate0/now 0.2.2-4build1 amd64 [installed,local]
libsasl2-2/now 2.1.28+dfsg1-5ubuntu3.1 amd64 [installed,local]
libsasl2-modules-db/now 2.1.28+dfsg1-5ubuntu3.1 amd64 [installed,local]
libsdl2-2.0-0/now 2.30.0+dfsg-1ubuntu3.1 amd64 [installed,local]
libseccomp2/now 2.5.5-1ubuntu3.1 amd64 [installed,local]
libselinux1/now 3.5-2ubuntu2.1 amd64 [installed,local]
libsemanage-common/now 3.5-1build5 all [installed,local]
libsemanage2/now 3.5-1build5 amd64 [installed,local]
libsensors-config/now 1:3.6.0-9build1 all [installed,local]
libsensors5/now 1:3.6.0-9build1 amd64 [installed,local]
libsepol2/now 3.5-2build1 amd64 [installed,local]
libserd-0-0/now 0.32.2-1 amd64 [installed,local]
libsframe1/now 2.42-4ubuntu2.10 amd64 [installed,local]
libsharpyuv-dev/now 1.3.2-0.4build3 amd64 [installed,local]
libsharpyuv0/now 1.3.2-0.4build3 amd64 [installed,local]
libshine3/now 3.1.1-2build1 amd64 [installed,local]
libslang2/now 2.3.3-3build2 amd64 [installed,local]
libsm6/now 2:1.2.3-1build3 amd64 [installed,local]
libsmartcols1/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
libsnappy1v5/now 1.1.10-1build1 amd64 [installed,local]
libsndfile1/now 1.2.2-1ubuntu5.24.04.1 amd64 [installed,local]
libsndio7.0/now 1.9.0-0.3build3 amd64 [installed,local]
libsodium23/now 1.0.18-1ubuntu0.24.04.1 amd64 [installed,local]
libsord-0-0/now 0.16.16-2build1 amd64 [installed,local]
libsoxr0/now 0.1.3-4build3 amd64 [installed,local]
libspatialite-dev/now 5.1.0-3build1 amd64 [installed,local]
libspatialite8t64/now 5.1.0-3build1 amd64 [installed,local]
libspeex1/now 1.2.1-2ubuntu2.24.04.1 amd64 [installed,local]
libsphinxbase3t64/now 0.8+5prealpha+1-17build2 amd64 [installed,local]
libsqlite3-0/now 3.45.1-1ubuntu2.7 amd64 [installed,local]
libsqlite3-dev/now 3.45.1-1ubuntu2.7 amd64 [installed,local]
libsratom-0-0/now 0.6.16-1build1 amd64 [installed,local]
libsrt1.5-gnutls/now 1.5.3-1build2 amd64 [installed,local]
libss2/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
libssh-4/now 0.10.6-2ubuntu0.4 amd64 [installed,local]
libssh-gcrypt-4/now 0.10.6-2ubuntu0.4 amd64 [installed,local]
libssh2-1-dev/now 1.11.0-4.1ubuntu0.24.04.3 amd64 [installed,local]
libssh2-1t64/now 1.11.0-4.1ubuntu0.24.04.3 amd64 [installed,local]
libssl-dev/now 3.0.13-0ubuntu3.15 amd64 [installed,local]
libssl3t64/now 3.0.13-0ubuntu3.15 amd64 [installed,local]
libstdc++-13-dev/now 13.3.0-6ubuntu2~24.04.1 amd64 [installed,local]
libstdc++6/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libsuperlu-dev/now 6.0.1+dfsg1-1build1 amd64 [installed,local]
libsuperlu6/now 6.0.1+dfsg1-1build1 amd64 [installed,local]
libsvtav1enc1d1/now 1.7.0+dfsg-2build1 amd64 [installed,local]
libswresample4/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libswscale7/now 7:6.1.1-3ubuntu5 amd64 [installed,local]
libsynctex2/now 2023.20230311.66589-9build3 amd64 [installed,local]
libsystemd0/now 255.4-1ubuntu8.15 amd64 [installed,local]
libsz2/now 1.1.2-1build1 amd64 [installed,local]
libtasn1-6/now 4.19.0-3ubuntu0.24.04.2 amd64 [installed,local]
libteckit0/now 2.5.12+ds1-1 amd64 [installed,local]
libtexlua53-5/now 2023.20230311.66589-9build3 amd64 [installed,local]
libthai-data/now 0.1.29-2build1 all [installed,local]
libthai0/now 0.1.29-2build1 amd64 [installed,local]
libtheora0/now 1.1.1+dfsg.1-16.1build3 amd64 [installed,local]
libtiff-dev/now 4.5.1+git230720-4ubuntu2.5 amd64 [installed,local]
libtiff6/now 4.5.1+git230720-4ubuntu2.5 amd64 [installed,local]
libtiffxx6/now 4.5.1+git230720-4ubuntu2.5 amd64 [installed,local]
libtinfo6/now 6.4+20240113-1ubuntu2 amd64 [installed,local]
libtirpc-common/now 1.3.4+ds-1.1build1 all [installed,local]
libtirpc-dev/now 1.3.4+ds-1.1build1 amd64 [installed,local]
libtirpc3t64/now 1.3.4+ds-1.1build1 amd64 [installed,local]
libtsan2/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libtwolame0/now 0.4.0-2build3 amd64 [installed,local]
libubsan1/now 14.2.0-4ubuntu2~24.04.1 amd64 [installed,local]
libudev1/now 255.4-1ubuntu8.15 amd64 [installed,local]
libudfread0/now 1.1.2-1build1 amd64 [installed,local]
libudunits2-0/now 2.2.28-7build1 amd64 [installed,local]
libudunits2-data/now 2.2.28-7build1 all [installed,local]
libudunits2-dev/now 2.2.28-7build1 amd64 [installed,local]
libunibreak5/now 5.1-2build1 amd64 [installed,local]
libunistring5/now 1.1-2build1.1 amd64 [installed,local]
libunwind8/now 1.6.2-3build1.1 amd64 [installed,local]
liburiparser-dev/now 0.9.7+dfsg-2build1 amd64 [installed,local]
liburiparser1/now 0.9.7+dfsg-2build1 amd64 [installed,local]
libusb-1.0-0/now 2:1.0.27-1 amd64 [installed,local]
libutempter0/now 1.2.1-3build1 amd64 [installed,local]
libuuid1/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
libuv1t64/now 1.48.0-1.1build1 amd64 [installed,local]
libva-drm2/now 2.20.0-2ubuntu0.1 amd64 [installed,local]
libva-x11-2/now 2.20.0-2ubuntu0.1 amd64 [installed,local]
libva2/now 2.20.0-2ubuntu0.1 amd64 [installed,local]
libvdpau1/now 1.5-2build1 amd64 [installed,local]
libvidstab1.1/now 1.1.0-2build1 amd64 [installed,local]
libvorbis0a/now 1.3.7-1build3 amd64 [installed,local]
libvorbisenc2/now 1.3.7-1build3 amd64 [installed,local]
libvorbisfile3/now 1.3.7-1build3 amd64 [installed,local]
libvpl2/now 2023.3.0-1build1 amd64 [installed,local]
libvpx9/now 1.14.0-1ubuntu2.3 amd64 [installed,local]
libvulkan1/now 1.3.275.0-1build1 amd64 [installed,local]
libwayland-client0/now 1.22.0-2.1build1 amd64 [installed,local]
libwayland-cursor0/now 1.22.0-2.1build1 amd64 [installed,local]
libwayland-egl1/now 1.22.0-2.1build1 amd64 [installed,local]
libwebp-dev/now 1.3.2-0.4build3 amd64 [installed,local]
libwebp7/now 1.3.2-0.4build3 amd64 [installed,local]
libwebpdecoder3/now 1.3.2-0.4build3 amd64 [installed,local]
libwebpdemux2/now 1.3.2-0.4build3 amd64 [installed,local]
libwebpmux3/now 1.3.2-0.4build3 amd64 [installed,local]
libwrap0/now 7.6.q-33 amd64 [installed,local]
libx11-6/now 2:1.8.7-1build1 amd64 [installed,local]
libx11-data/now 2:1.8.7-1build1 all [installed,local]
libx11-xcb1/now 2:1.8.7-1build1 amd64 [installed,local]
libx264-164/now 2:0.164.3108+git31e19f9-1 amd64 [installed,local]
libx265-199/now 3.5-2build1 amd64 [installed,local]
libx265-dev/now 3.5-2build1 amd64 [installed,local]
libxau6/now 1:1.0.9-1build6 amd64 [installed,local]
libxaw7/now 2:1.0.14-1build2 amd64 [installed,local]
libxcb-dri3-0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-glx0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-present0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-randr0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-render0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-shape0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-shm0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-sync1/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb-xfixes0/now 1.15-1ubuntu2 amd64 [installed,local]
libxcb1/now 1.15-1ubuntu2 amd64 [installed,local]
libxcursor1/now 1:1.2.1-1build1 amd64 [installed,local]
libxdmcp6/now 1:1.1.3-0ubuntu6 amd64 [installed,local]
libxerces-c-dev/now 3.2.4+debian-1.2ubuntu2 amd64 [installed,local]
libxerces-c3.2t64/now 3.2.4+debian-1.2ubuntu2 amd64 [installed,local]
libxext6/now 2:1.3.4-1build2 amd64 [installed,local]
libxfixes3/now 1:6.0.0-2build1 amd64 [installed,local]
libxi6/now 2:1.8.1-1build1 amd64 [installed,local]
libxkbcommon0/now 1.6.0-1build1 amd64 [installed,local]
libxml2-dev/now 2.9.14+dfsg-1.3ubuntu3.8 amd64 [installed,local]
libxml2/now 2.9.14+dfsg-1.3ubuntu3.8 amd64 [installed,local]
libxmu6/now 2:1.1.3-3build2 amd64 [installed,local]
libxpm4/now 1:3.5.17-1build2 amd64 [installed,local]
libxrandr2/now 2:1.5.2-2build1 amd64 [installed,local]
libxrender1/now 1:0.9.10-1.1build1 amd64 [installed,local]
libxshmfence1/now 1.3-1build5 amd64 [installed,local]
libxss1/now 1:1.2.3-1build3 amd64 [installed,local]
libxt6t64/now 1:1.2.1-1.2build1 amd64 [installed,local]
libxv1/now 2:1.0.11-1.1build1 amd64 [installed,local]
libxvidcore4/now 2:1.3.7-1build1 amd64 [installed,local]
libxxf86vm1/now 1:1.1.4-1build4 amd64 [installed,local]
libxxhash0/now 0.8.2-2build1 amd64 [installed,local]
libyaml-0-2/now 0.2.5-1build1 amd64 [installed,local]
libzimg2/now 3.0.5+ds1-1build1 amd64 [installed,local]
libzix-0-0/now 0.4.2-2build1 amd64 [installed,local]
libzmq5/now 4.3.5-1build2 amd64 [installed,local]
libzstd-dev/now 1.5.5+dfsg2-2build1.1 amd64 [installed,local]
libzstd1/now 1.5.5+dfsg2-2build1.1 amd64 [installed,local]
libzvbi-common/now 0.2.42-2 all [installed,local]
libzvbi0t64/now 0.2.42-2 amd64 [installed,local]
libzzip-0-13t64/now 0.13.72+dfsg.1-1.2build1 amd64 [installed,local]
linux-libc-dev/now 6.8.0-124.124 amd64 [installed,local]
locales/now 2.39-0ubuntu8.7 all [installed,local]
login/now 1:4.13+dfsg1-4ubuntu3.2 amd64 [installed,local]
logsave/now 1.47.0-2.4~exp1ubuntu4.1 amd64 [installed,local]
lto-disabled-list/now 47 all [installed,local]
m4/now 1.4.19-4build1 amd64 [installed,local]
make/now 4.3-4.1build2 amd64 [installed,local]
mawk/now 1.3.4.20240123-1build1 amd64 [installed,local]
media-types/now 10.1.0 all [installed,local]
mesa-libgallium/now 25.2.8-0ubuntu0.24.04.1 amd64 [installed,local]
mount/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
mysql-common/now 5.8+1.1.0build1 all [installed,local]
nano-tiny/now 7.2-2ubuntu0.2 amd64 [installed,local]
nano/now 7.2-2ubuntu0.2 amd64 [installed,local]
ncurses-base/now 6.4+20240113-1ubuntu2 all [installed,local]
ncurses-bin/now 6.4+20240113-1ubuntu2 amd64 [installed,local]
netbase/now 6.4 all [installed,local]
netcat-openbsd/now 1.226-1ubuntu2 amd64 [installed,local]
ocl-icd-libopencl1/now 2.3.2-1build1 amd64 [installed,local]
openssh-client/now 1:9.6p1-3ubuntu13.18 amd64 [installed,local]
openssh-server/now 1:9.6p1-3ubuntu13.18 amd64 [installed,local]
openssh-sftp-server/now 1:9.6p1-3ubuntu13.18 amd64 [installed,local]
openssl/now 3.0.13-0ubuntu3.15 amd64 [installed,local]
p7zip-full/now 16.02+transitional.1 all [installed,local]
p7zip/now 16.02+transitional.1 all [installed,local]
pandoc-data/now 3.1.3-1 all [installed,local]
pandoc/now 3.1.3+ds-2 amd64 [installed,local]
passwd/now 1:4.13+dfsg1-4ubuntu3.2 amd64 [installed,local]
patch/now 2.7.6-7build3 amd64 [installed,local]
perl-base/now 5.38.2-3.2ubuntu0.2 amd64 [installed,local]
perl-modules-5.38/now 5.38.2-3.2ubuntu0.2 all [installed,local]
perl/now 5.38.2-3.2ubuntu0.2 amd64 [installed,local]
pfb2t1c2pfb/now 0.3-11build1 amd64 [installed,local]
pinentry-curses/now 1.2.1-3ubuntu5 amd64 [installed,local]
pkg-config/now 1.8.1-2build1 amd64 [installed,local]
pkgconf-bin/now 1.8.1-2build1 amd64 [installed,local]
pkgconf/now 1.8.1-2build1 amd64 [installed,local]
poppler-data/now 0.4.12-1 all [installed,local]
preview-latex-style/now 13.2-1 all [installed,local]
procps/now 2:4.0.4-4ubuntu3.2 amd64 [installed,local]
proj-data/now 9.4.0-1build2 all [installed,local]
python3-minimal/now 3.12.3-0ubuntu2.1 amd64 [installed,local]
python3.12-minimal/now 3.12.3-1ubuntu0.16 amd64 [installed,local]
python3.12/now 3.12.3-1ubuntu0.16 amd64 [installed,local]
python3/now 3.12.3-0ubuntu2.1 amd64 [installed,local]
readline-common/now 8.2-4build1 all [installed,local]
rpcsvc-proto/now 1.4.2-0ubuntu7 amd64 [installed,local]
rsync/now 3.2.7-1ubuntu1.5 amd64 [installed,local]
run-one/now 1.17-0ubuntu2 all [installed,local]
screen/now 4.9.1-1ubuntu1 amd64 [installed,local]
sed/now 4.9-2ubuntu0.24.04.1 amd64 [installed,local]
sensible-utils/now 0.0.22 all [installed,local]
shared-mime-info/now 2.4-4 amd64 [installed,local]
strace/now 6.8-0ubuntu2 amd64 [installed,local]
sudo/now 1.9.15p5-3ubuntu5.24.04.2 amd64 [installed,local]
sysvinit-utils/now 3.08-6ubuntu3 amd64 [installed,local]
t1utils/now 1.41-4build3 amd64 [installed,local]
tar/now 1.35+dfsg-3build1 amd64 [installed,local]
teckit/now 2.5.12+ds1-1 amd64 [installed,local]
tex-common/now 6.18 all [installed,local]
texlive-base/now 2023.20240207-1 all [installed,local]
texlive-binaries/now 2023.20230311.66589-9build3 amd64 [installed,local]
texlive-fonts-recommended/now 2023.20240207-1 all [installed,local]
texlive-latex-base/now 2023.20240207-1 all [installed,local]
texlive-latex-extra/now 2023.20240207-1 all [installed,local]
texlive-latex-recommended/now 2023.20240207-1 all [installed,local]
texlive-pictures/now 2023.20240207-1 all [installed,local]
texlive-plain-generic/now 2023.20240207-1 all [installed,local]
texlive-xetex/now 2023.20240207-1 all [installed,local]
tini/now 0.19.0-1 amd64 [installed,local]
tipa/now 2:1.3-21 all [installed,local]
tmux/now 3.4-1ubuntu0.1 amd64 [installed,local]
tzdata/now 2026a-0ubuntu0.24.04.1 all [installed,local]
ubuntu-keyring/now 2023.11.28.1 all [installed,local]
ucf/now 3.0043+nmu1 all [installed,local]
unixodbc-common/now 2.3.12-1ubuntu0.24.04.1 all [installed,local]
unixodbc-dev/now 2.3.12-1ubuntu0.24.04.1 amd64 [installed,local]
unminimize/now 0.2.1 amd64 [installed,local]
unzip/now 6.0-28ubuntu4.1 amd64 [installed,local]
util-linux/now 2.39.3-9ubuntu6.5 amd64 [installed,local]
vim-common/now 2:9.1.0016-1ubuntu7.20 all [installed,local]
vim-runtime/now 2:9.1.0016-1ubuntu7.20 all [installed,local]
vim-tiny/now 2:9.1.0016-1ubuntu7.20 amd64 [installed,local]
vim/now 2:9.1.0016-1ubuntu7.20 amd64 [installed,local]
wget/now 1.21.4-1ubuntu4.5 amd64 [installed,local]
x11-common/now 1:7.7+23ubuntu3 all [installed,local]
xclip/now 0.13-3 amd64 [installed,local]
xdg-utils/now 1.1.3-4.1ubuntu3 all [installed,local]
xfonts-encodings/now 1:1.0.5-0ubuntu2 all [installed,local]
xfonts-utils/now 1:7.7+6build3 amd64 [installed,local]
xkb-data/now 2.41-2ubuntu1.1 all [installed,local]
xz-utils/now 5.6.1+really5.4.5-1ubuntu0.3 amd64 [installed,local]
zlib1g-dev/now 1:1.3.dfsg-3.1ubuntu2.1 amd64 [installed,local]
zlib1g/now 1:1.3.dfsg-3.1ubuntu2.1 amd64 [installed,local]
```
</details>