# Search events

How to serach

| Parameter | Value |
|----------|------------------------------------------|
| URL:     | http://api.ifcityevent.com/events/search |
| Method:  | Post                                     |
| Headers: | Content-Type: application/json           |
| Body: | See below |

    {
        periods*: ["today"], //TODO
        categories*: ["sport", "teatr"],
        show_invalid*: false, //TODO
        sort*: ["date", "name"] //TODO
    }

## Body examples

### Search sport and teatr events
    
    {
        categories*: ["sport", "teatr"]
    }

*TODO*

Note: All params, marked * are optional. If parameter empty, system returns default data

| Parameter | Empty result |
|-|-|
| categories | event category does not matter |

# Entities

## Categories

| Category | Label |
|-|-|
| not_set | Масовий захід |
| film | Кіно |
| exibition | Виставка |
| concert | Концерт |
| disco | Диско |
| sport | Спорт |
| teatr | Театр |
| attention | Увага |

