# Frontend
## File structure

## Naming conventions

----
# Backend
## File structure

<span> Backend/ </span><br>
<span>├── app/ </span><br>
<span>|   ├── api/        #fastapi routers </span><br>
<span>|   ├── core/       #cross cutting concerns that all modules require handled here (config.py, security.py etc...)</span><br>
<span>|   ├── database/   #everything for the PostgreSQL</span><br>
<span>|   ├── ai/         #Where the best trained ai model goes</span><br>
<span>|   ├── training/   #Where the code to train the different ai model goes</span><br>
<span>|   ├── tests/      #pyTest suite</span><br>
<span>|   └── auth/       #authorization logic here</span><br>
<span>├── requirements/</span><br>
<span>|  └── base.txt</span><br>
<span>├── DockerFile</span><br>
<span>├── docker-entrypoint.sh</span><br>
<span>├── init_db.py   # A script to initialise the first user that go into the database using the .env</span><br>
<span>└── .dockerignore</span><br>

## Naming Conventions

Variable: snake case 
 with the regular expression ^[a-z_][a-z0-9_]*$.
Classes: camel case