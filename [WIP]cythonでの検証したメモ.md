cythonのインストール
```
pip install cython
```

setup.pyを作成
```
cat <<EOF>setup.py
from distutils.core import setup
from Cython.Build import cythonize

setup(ext_modules=cythonize("treeml.py",compiler_directives={'language_level' : "3"}))
EOF
```
cythonモジュールの生成
```
python setup.py build_ext --inplace
```
共有ライブラリの作成中
```
gcc -I/usr/include/python3.8 treeml.c treeml.cpython-38-x86_64-linux-gnu.so -fPIC -shared -lpython3.8 -o treeml.so
```
