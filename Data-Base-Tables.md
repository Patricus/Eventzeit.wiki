| Users           | Nullable? | DataType    |    Key?     | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:  |   :-----:   |
| id              |  False    |    int      |  PK(SERIAL) |    N/A      |
| username        | False     | string(30)  |     N/A     |    No       |
| email           | False     | string(255) |     N/A     |    No       |      
| avatar          | False     | string(255) |    N/A      |    Yes      |
| hashed password | False     | string(255) |    N/A      |    No       |



| Events          | Nullable? | DataType    |    Key?     | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:  |   :-----:   |
| id              |  False    |    int      |  PK(SERIAL) |    N/A      |
| user id         | False     | string(30)  |     N/A     |    No       |
| catagory        | False     | string(255) |     N/A     |    No       |      
| avatar          | False     | string(255) |    N/A      |    Yes      |
| hashed password | False     | string(255) |    N/A      |    No       |