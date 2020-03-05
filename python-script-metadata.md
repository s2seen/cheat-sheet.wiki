### Script fullname using package os

`import os`

`os.path.realpath(__file__)` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns script fullname_

`os.path.basename(__file__)` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns script name only_

`os.path.dirname(__file__)`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns relative directory path_

`os.path.abspath(__file__)`  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns script absolute path_


### Using package inspect

`import inspect`

`inspect.stack()[0][1]` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns the current frame in stack_

`inspect.getfile(inspect.currentframe())` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns current 

`inspect.stack()[1][1]` &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _## returns the name of script that called the current frame_