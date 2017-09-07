ACIS-Python can work with a proper ACIS license and the good thing is that you don't have to compile the module with the license key!

In addition to the Python-wrapped version of ACIS, this package provides a license key reading function in _utilities.py_ file, which is `read_spa_license_key()`. All examples in this repository use this function to read the license key.

In this wiki page, I will try to explain how to create your license file. I will assume that you were able to compile and install the module without any problems.

## Step 1: Get your license

Contact Spatial Corp to get a license key for ACIS. This is something you need to solve, because I don't (and definitely can't) provide license keys to you in any way.

## Step 2: Download the CPP file from Spatial Licensing System

After getting the license, go to Spatial Corp.'s download site and create/download your license. You will download a .cpp file, something like `spa_unlock_<ALKindex>.cpp` where ALK means _Application License Key_. E-mail them, call them or ask them via Twitter, they all work :)

## Step 3: Create the license file

Copy the value of the `unlock_str` variable into a separate text file and name it as _license.txt_.

## Step 4: Run examples

Put _license.txt_ file that you have just created into the `examples` directory and run any of the examples, such as

```
python -i 01_generate_solid_block.py
```

And, you are all set!

Please let me know if you have any questions.