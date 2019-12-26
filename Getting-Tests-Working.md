Tests in LLVM are driven by Python scripts.
After a complete build and install (cmake) these are not installed.

See Also: https://llvm.org/docs/TestingGuide.html
See Also: https://llvm.org/docs/CommandGuide/lit.html

`lit` is the driver that launches test scripts (via a runner).

If you type `lit` on the command line, it cant find it.

Make sure Python package manager `PIP` is installed (`sudo apt install python-pip`).

Install `setuptools` the `lit` script depends upon: `pip install setuptools`.

Now install `lit` to be used globally from the `llvm-project/llvm` folder run: 
```bash
sudo python /utils/lit/setup.py install
```

There is also (what seems to be a `lit` wrapper) `llvm-lit`. Call it through the build bin folder like so: `llvm-project/build/bin/llvm-lit llvm-project/llvm/test/CodeGen/mybackend`