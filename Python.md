# Python Environment

## Python set up

Download and install python. [python website](https://www.python.org/downloads/)
We use python2.7. LimaCharlie was written using python2.7 and therefore to use the SDK we must use the correct version of python.

Install the `limacharlie` library. To do this s type in `sudo pip install limacharlie` in terminal and it will be installed.

Have `unittest` installed and any other library that seems to stop running the python script. To install these libraries follow the same instruction for limacharlie but replace `limacharlie` with the desired library.

## Getting python running in IntelliJ

- Go to Project Settings -> SDKs -> Add New SDK -> Python SDK
- Select the System Interpreter  
- Then select your `python2.7`
- Press Ok
- Press Ok to accept all changes
- You might be prompted with a configure message, simply press ok to all options and you will be good to go

Note download the soar.iml file and place it inside .idea directory and the environment should be set up for you. Might have to follow simple instructions to let IntelliJ know where python is located. T

## Testing Environment

The python testing directory is located at `src/test/python`. Here is where you can create your classes and import the necessary methods that will be tested. For example if we wanted to test the `extract_basename` method from the `LimaCharlieConstructor.py` script we should write something like so:

```python
from unittest import TestCase
from src.main.python.LimaCharlieConstructor import extract_basename

class TestExtract_basename(TestCase):
    def test_extract_basename(self):
        actual = extract_basename("helloworld/this/is/me.txt")
        expected = "me.txt"
        self.assertEqual(expected, actual)
```