```
$ uname -a
Linux rpi-media 6.1.21-v8+ #1642 SMP PREEMPT Mon Apr  3 17:24:16 BST 2023 aarch64 GNU/Linux
```
```
$ cat /etc/os-release 
PRETTY_NAME="Debian GNU/Linux 11 (bullseye)"
NAME="Debian GNU/Linux"
VERSION_ID="11"
VERSION="11 (bullseye)"
VERSION_CODENAME=bullseye
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```
```
$ bazel --version
bazel 5.3.0- (@non-git)

$ gcc --version
gcc (Debian 10.2.1-6) 10.2.1 20210110
Copyright (C) 2020 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

$ java --version
openjdk 11.0.18 2023-01-17
OpenJDK Runtime Environment (build 11.0.18+10-post-Debian-1deb11u1)
OpenJDK 64-Bit Server VM (build 11.0.18+10-post-Debian-1deb11u1, mixed mode)
```
```
$ apt list | grep protobuf-compiler
protobuf-compiler-grpc-java-plugin/stable 1.26.0+ds-1 arm64
protobuf-compiler-grpc-java-plugin/stable 1.26.0+ds-1 armhf
protobuf-compiler-grpc/stable 1.30.2-3 arm64
protobuf-compiler-grpc/stable 1.30.2-3 armhf
protobuf-compiler/stable,now 3.12.4-1 arm64 [installed]
protobuf-compiler/stable 3.12.4-1 armhf

$ apt list | grep zram
udisks2-zram/stable 2.9.2-2+deb11u1 arm64
udisks2-zram/stable 2.9.2-2+deb11u1 armhf
zram-tools/stable,stable 0.3.3.1-1 all
```
```
$ python3 --version
Python 3.9.2

$ pip3 --version
pip 23.1.2 from /home/pi/python3.9-cesty/lib/python3.9/site-packages/pip (python 3.9)

$ pip3 list
Package                       Version
----------------------------- --------------
absl-py                       1.4.0
anyio                         3.6.2
apache-beam                   2.46.0
argon2-cffi                   21.3.0
argon2-cffi-bindings          21.2.0
array-record                  0.2.0
arrow                         1.2.3
asttokens                     2.2.1
astunparse                    1.6.3
attrs                         23.1.0
avro-python3                  1.10.2
backcall                      0.2.0
beautifulsoup4                4.12.2
bleach                        6.0.0
cachetools                    5.3.0
certifi                       2022.12.7
cffi                          1.15.1
charset-normalizer            3.1.0
click                         8.1.3
cloudpickle                   2.2.1
colorama                      0.4.6
comm                          0.1.3
contextlib2                   21.6.0
contourpy                     1.0.7
crcmod                        1.7
cycler                        0.11.0
Cython                        0.29.34
debugpy                       1.6.7
decorator                     5.1.1
defusedxml                    0.7.1
dill                          0.3.1.1
dm-tree                       0.1.8
docopt                        0.6.2
etils                         1.2.0
executing                     1.2.0
fastavro                      1.7.3
fasteners                     0.18
fastjsonschema                2.16.3
filelock                      3.12.0
flatbuffers                   20181003210633
fonttools                     4.39.3
fqdn                          1.5.1
gast                          0.4.0
gdown                         4.7.1
gin-config                    0.5.0
google-api-core               2.11.0
google-api-python-client      2.86.0
google-auth                   2.17.3
google-auth-httplib2          0.1.0
google-auth-oauthlib          0.4.6
google-pasta                  0.2.0
googleapis-common-protos      1.59.0
grpcio                        1.54.0
h5py                          3.8.0
hdfs                          2.7.0
httplib2                      0.21.0
idna                          3.4
importlib-metadata            6.6.0
importlib-resources           5.12.0
ipykernel                     6.22.0
ipython                       8.13.2
ipython-genutils              0.2.0
ipywidgets                    8.0.6
isoduration                   20.11.0
jax                           0.4.8
jedi                          0.18.2
Jinja2                        3.1.2
joblib                        1.2.0
jsonpointer                   2.3
jsonschema                    4.17.3
jupyter                       1.0.0
jupyter_client                8.2.0
jupyter-console               6.6.3
jupyter_core                  5.3.0
jupyter-events                0.6.3
jupyter_server                2.5.0
jupyter_server_terminals      0.4.4
jupyterlab-pygments           0.2.2
jupyterlab-widgets            3.0.7
kaggle                        1.5.13
keras                         2.10.0
Keras-Preprocessing           1.1.2
kiwisolver                    1.4.4
libclang                      16.0.0
lvis                          0.5.3
lxml                          4.9.2
Markdown                      3.4.3
MarkupSafe                    2.1.2
matplotlib                    3.7.1
matplotlib-inline             0.1.6
mistune                       2.0.5
ml-dtypes                     0.1.0
nbclassic                     1.0.0
nbclient                      0.7.4
nbconvert                     7.3.1
nbformat                      5.8.0
nest-asyncio                  1.5.6
notebook                      6.5.4
notebook_shim                 0.2.3
numpy                         1.23.5
oauth2client                  4.1.3
oauthlib                      3.2.2
object-detection              0.1
objsize                       0.6.1
opencv-python                 4.7.0.72
opencv-python-headless        4.7.0.72
opt-einsum                    3.3.0
orjson                        3.8.11
packaging                     23.1
pandas                        2.0.1
pandocfilters                 1.5.0
parso                         0.8.3
pexpect                       4.8.0
pickleshare                   0.7.5
Pillow                        9.5.0
pip                           23.1.2
pkg_resources                 0.0.0
platformdirs                  3.5.0
portalocker                   2.7.0
prometheus-client             0.16.0
promise                       2.3
prompt-toolkit                3.0.38
proto-plus                    1.22.2
protobuf                      3.19.6
psutil                        5.9.5
ptyprocess                    0.7.0
pure-eval                     0.2.2
py-cpuinfo                    9.0.0
pyarrow                       9.0.0
pyasn1                        0.5.0
pyasn1-modules                0.3.0
pycocotools                   2.0.6
pycparser                     2.21
pydot                         1.4.2
Pygments                      2.15.1
pymongo                       3.13.0
pyparsing                     2.4.7
pyrsistent                    0.19.3
PySocks                       1.7.1
python-dateutil               2.8.2
python-json-logger            2.0.7
python-slugify                8.0.1
pytz                          2023.3
PyYAML                        6.0
pyzmq                         25.0.2
qtconsole                     5.4.2
QtPy                          2.3.1
regex                         2023.5.5
requests                      2.29.0
requests-oauthlib             1.3.1
rfc3339-validator             0.1.4
rfc3986-validator             0.1.1
rsa                           4.9
sacrebleu                     2.2.0
scikit-learn                  1.2.2
scipy                         1.10.1
Send2Trash                    1.8.2
sentencepiece                 0.1.99
seqeval                       1.2.2
setuptools                    44.1.1
six                           1.16.0
sniffio                       1.3.0
soupsieve                     2.4.1
stack-data                    0.6.2
tabulate                      0.9.0
tensorboard                   2.10.1
tensorboard-data-server       0.6.1
tensorboard-plugin-wit        1.8.1
tensorflow                    2.10.0
tensorflow-addons             0.20.0
tensorflow-cpu-aws            2.10.0
tensorflow-datasets           4.9.0
tensorflow-estimator          2.10.0
tensorflow-hub                0.13.0
tensorflow-io                 0.32.0
tensorflow-io-gcs-filesystem  0.32.0
tensorflow-metadata           1.13.0
tensorflow-model-optimization 0.7.4
termcolor                     2.3.0
terminado                     0.17.1
text-unidecode                1.3
tf-models-official            2.5.1
tf-slim                       1.1.0
threadpoolctl                 3.1.0
tinycss2                      1.2.1
toml                          0.10.2
tornado                       6.3.1
tqdm                          4.65.0
traitlets                     5.9.0
typeguard                     2.13.3
typing_extensions             4.5.0
tzdata                        2023.3
uri-template                  1.2.0
uritemplate                   4.1.1
urllib3                       1.26.15
wcwidth                       0.2.6
webcolors                     1.13
webencodings                  0.5.1
websocket-client              1.5.1
Werkzeug                      2.3.3
wheel                         0.40.0
widgetsnbextension            4.0.7
wrapt                         1.14.1
zipp                          3.15.0
zstandard                     0.21.0
```

