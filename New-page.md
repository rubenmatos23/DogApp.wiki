
        "user_id": X
        "habit_id": Y,
        "progress": {
                "start_date": "2025-06-02",
                "days": 40,
                "type": 1,
                "value": 20
          }

POST:

api/habits/user/

todos los endpoints ahora empiezan con api/<xxxx>

ids de usuario para cada uno:

ruben: 2
eder: 3
daniel: 4

para obtener los habitos del usuario:

GET:

habits/user/<int: id>/

data que devuelve:

        "id": int,
        "habit_id": int,
        "name": string,
        "description": string