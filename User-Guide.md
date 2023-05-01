# Installation
The only modulo we are using is the PySide6. If you already have it installed then you can skip this step.

Otherwise, do the command as follow:

```pip install -r requirements.txt```

# Run the program
With the PySide6 installed in your local machine. You can start the program by running:

`python3 main.py`

The login window will pop up.
 
<img src="https://user-images.githubusercontent.com/59976512/235404551-52af9801-de41-4688-a067-fd65c2b6ab3b.png" alt="image" width="300" height="300">


You can login with `admin` and `changeme`. From then, you can sign up for all your waiters/waitress.

<img src="https://user-images.githubusercontent.com/59976512/235404746-44217cb0-4495-435f-b120-32ff3e9dbb2c.png" alt="image" width="300" height="300">
<img src="https://user-images.githubusercontent.com/59976512/235404812-20e02139-b8fa-4ae7-b9b1-3137dfcbdff2.png" alt="image" width="300" height="300">



For waiters/waitress, after the sign up finished by the manager/admin, they can login with their own username and password.

<img src="https://user-images.githubusercontent.com/59976512/235405071-ca0c04da-1cb0-423d-a072-fa973d595d41.png" alt="image" width="300" height="300">


After login they can add table, assign customer, store or delete customers' information of the tables. However, they will only be able to see the name and orders of the customer not any other information of the customers.

<img src="https://user-images.githubusercontent.com/59976512/235404928-85c9799d-aa55-4028-af37-ab0b95a7a26d.png" alt="image" width="300" height="300">
<img src="https://user-images.githubusercontent.com/59976512/235404988-0c6a8e65-0643-4588-9e40-2f1d90b6ba6a.png" alt="image" width="300" height="300">

# Security Notes
- After initial login with `admin`, please make sure to sign up a new manager account and delete the `admin` account as it was default.
- The 2 database that stores the information of the waiters/waitress and customers are currently created in the local machine. They are also included in the project. You might want to change the name of the database and also maybe stored in somewhere else.
- There are couple test/default waiters/waitress accounts. You might want to delete them as well.

# License/Copyright
MIT License

Copyright (c) 2023 cyber-shield427

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

