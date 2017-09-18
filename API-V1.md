# Search events

How to serach

| Parameter | Value |
|----------|------------------------------------------|
| URL:     | http://api.ifcityevent.com/events/search |
| Method:  | Post                                     |
| Headers: | Content-Type: application/json           |

Body 
    
    {
        categories*: ["sport", "teatr"]
        // TODO
    }

Note: All params, marked * are optional. If parameter empty, system returns default data

| Parameter | Empty result |
|-|-|
| categories | events with all categories |
