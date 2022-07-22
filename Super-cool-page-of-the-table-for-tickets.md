| Ticket          | Nullable? | DataType    |    Key?     | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:  |   :-----:   |
| id              |  False    |    int      |  PK(SERIAL) |    N/A      |
| event_id        |  False    |    int      |  FK(Events) |    No       |
| user_id         |  False    |    int      |  FK(Users)  |    No       |
| attendent_name  |  False    | string(255) |    N/A      |    No       |
| for_sale        |  False    |  boolean    |    N/A      |  Yes(False) |
