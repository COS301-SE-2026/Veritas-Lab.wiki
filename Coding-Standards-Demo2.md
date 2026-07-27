# Frontend
## File structure

## Naming conventions

----
# Backend
## File structure

Backend/
<div>├── app/ </div>
|   ├── api/        #fastapi routers
|   ├── core/       #cross cutting concerns that all modules require handled here (config.py, security.py etc...)
|   ├── database/   #everything for the PostgreSQL
|   ├── ai/         #Where the best trained ai model goes
|   ├── training/   #Where the code to train the different ai model goes
|   ├── tests/      #pyTest suite
|   └── auth/       #authorization logic here
├── requirements/
|  └── base.txt
├── DockerFile
├── docker-entrypoint.sh
├── init_db.py   # A script to initialise the first user that go into the database using the .env
└── .dockerignore

## Naming Conventions

Variable: snake case 
 with the regular expression ^[a-z_][a-z0-9_]*$.
Classes: camel case