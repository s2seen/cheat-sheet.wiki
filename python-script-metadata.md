### Script fullname using package os

`import os`

`os.path.realpath(__file__)` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns script fullname_

`os.path.basename(__file__)` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns script name only_

`os.path.dirname(__file__)`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns relative directory path_

`os.path.abspath(__file__)`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns script absolute path_


### Using package inspect

`import inspect`

`inspect.stack()[0][1]` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns the current frame in stack_

`inspect.getfile(inspect.currentframe())` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns current frame_

`inspect.stack()[1][1]` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns the name of script that called the current frame_


### Using package sys

`import sys`

`sys.argv[0]` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _##returns the name of current executing script_

`sys.path[0]` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns the path of current executing script_

### Using package pathlib

`Path(__file__).resolve()` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## Returns the current file_

`Path(__file__).parent().resolve()` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## Returns the current path_ 

