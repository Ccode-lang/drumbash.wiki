# This is the Python API docs
The docs are made to make file operations easier. Currently, the api is not developed enough to make many docs.
## drumver()
The drumver function is used to get the drum API version installed on the system.
```python
import api
print(api.drumver())
```
Output (may vary):
```
drum bash py api 0.0.1
```
## createfile()
The createfile() function is used to create files in the current directory.  
It returns an integer error code.
```python
error = api.createfile("test")
print(str(error))
```
Output:
```
0
```
## filecheck()
The filecheck() function is used to see if a file exists.
It returns a bool value.
```python
exists = api.filecheck("test")
if exists:
    print("file test exists")
else:
    print("file test does not exist")
```
Output if it exists:
```
file test exists
```
Output if it does not exist:
```
file test does not exist
```