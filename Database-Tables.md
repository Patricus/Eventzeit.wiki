| Users           | Nullable? | DataType    |    Key?     | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:  |   :-----:   |
| id              |  False    |    int      |  PK(SERIAL) |    N/A      |
| username        | False     | string(30)  |     N/A     |    NO       |
| email           | False     | string(255) |     N/A     |    NO       |      
| avatar          | False     | string(255) |    N/A      |    YES      |
| hashed password | False     | string(255) |    N/A      |    NO       |



| Events            | Nullable? | DataType    |    Key?     | Default Val |
| :-----:           | :-----:   | :-------:   |   :------:  |   :-----:   |
| id                |  False    |    int      |  PK(SERIAL) |    N/A      |
| user_id           | False     |    int      | FK(user.id) |    NO       |
| category          | False     | string(255) |     N/A     |    NO       |
| name              |  False    | string(100) |     N/A     |     NO      | 
| event_image_url   |   False   | string(255) |     N/A     |     YES     |
| date              |   False   |  datetime   |     N/A     |      NO     | 
| description       |  True     |   text      |     N/A     |      NO     |
|      price        |  False    |    float    |     N/A     |     NO      |   
| max_occupancy     |  False    |    int      |     N/A     |     NO      |
| tickets_available |   True    |     int     |     N/A     |     YES     | 
| street_address    |  False    | string(255) |    N/A      |    NO       |
|   city            |   False   | string(255) |    N/A      |     NO      |
|   state           |   False   | string(100) |    N/A      |     NO      |
|  zip_code         |  False    |   int       |    N/A      |     NO      |



| Bookmarks       | Nullable? | DataType    |    Key?     | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:  |   :-----:   |
| id              |  False    |    int      |  PK(SERIAL) |    N/A      |
| user_id         | False     |    int      |     N/A     |    No       |
| event_id        | False     |    int      |     N/A     |    No       |
| title           | False     | String(100) |     N/A     |    No       |


| Categories      | Nullable? | DataType    |    Key?     | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:  |   :-----:   |
| id              |  False    |    int      |  PK(SERIAL) |    N/A      |
| type            |  False    |  String(20) |     N/A     |    No       | 



| Ticket          | Nullable? | DataType    |    Key?     | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:  |   :-----:   |
| id              |  False    |    int      |  PK(SERIAL) |    N/A      |
| event_id        |  False    |    int      |  FK(Events) |    No       |
| user_id         |  False    |    int      |  FK(Users)  |    No       |
| attendent_name  |  False    | string(255) |    N/A      |    No       |

  
