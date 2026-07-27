# Frontend
## File structure

## Naming conventions

----
# Backend
## File structure

<span> Backend/ </span>
<span>├── app/ </span>
<span>|   ├── api/        #fastapi routers </span>
<span>|   ├── core/       #cross cutting concerns that all modules require handled here (config.py, security.py etc...)</span>
<span>|   ├── database/   #everything for the PostgreSQL</span>
<span>|   ├── ai/         #Where the best trained ai model goes</span>
<span>|   ├── training/   #Where the code to train the different ai model goes</span>
<span>|   ├── tests/      #pyTest suite</span>
<span>|   └── auth/       #authorization logic here</span>
<span>├── requirements/</span>
<span>|  └── base.txt</span>
<span>├── DockerFile</span>
<span>├── docker-entrypoint.sh</span>
<span>├── init_db.py   # A script to initialise the first user that go into the database using the .env</span>
<span>└── .dockerignore</span>

## Naming Conventions

Variable: snake case 
 with the regular expression ^[a-z_][a-z0-9_]*$.
Classes: camel case