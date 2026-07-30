# Frontend
## File structure
## Frontend File Structure
```
frontend/
├── public/ # Next.js application
├── src/ # src
│   ├── app/ # Pages
│   │   ├── (auth)/ # auth
│   │   │   ├── landing/ # landing page
│   │   │   │   └── page.tsx
│   │   │   ├── login/ # login page
│   │   │   │   └── page.tsx
│   │   │   └── register/ # register page
│   │   │       └── page.tsx
│   │   └── (sidebar)/ # any page located n sidebar
│   │       ├── admin/ # admin page
│   │       │   └── page.tsx
│   │       ├── dashboard/ # Dashboard page
│   │       │   └── page.tsx
│   │       ├── case-page/ # case page
│   │       │   └── page.tsx
│   │       ├── workbench/ # workbench page
│   │       │   └── page.tsx
│   │       ├── help/ # help page
│   │       │   └── page.tsx
│   │       └── layout.tsx
│   ├── assets/ # Icons, fonts, etc 
│   ├── components/ # Reusable components
|   |   ├── commons/ # Larger components
|   |   └── ui/ # Small atomic components
│   ├── hooks/ # Custom react hooks
│   ├── styles/ # CSS and stylings
│   └── types/ # Custom interfaces/types to used
├── .gitignore
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── README.md
└── tsconfig.json
```

## Naming conventions
- camel case used for everything
- Constants in capital letters

## General practices
- Opening curly braces must not be on a new line

## Coding Languages
- TypeScript
----
# Backend
## File structure

<span>Backend/ </span><br>
<span>├── app/ </span><br>
<span>|   ├── api/        #fastapi routers </span><br>
<span>|   ├── core/       #cross cutting concerns that all modules require handled here (config.py, security.py etc...)</span><br>
<span>|   ├── database/   #everything for the PostgreSQL</span><br>
<span>|   ├── ai/         #Where the best trained ai model goes</span><br>
<span>|   ├── training/   #Where the code to train the different ai model goes</span><br>
<span>|   ├── tests/      #pyTest suite</span><br>
<span>|   └── auth/       #authorization logic here</span><br>
<span>├── requirements/</span><br>
<span>|   └── base.txt</span><br>
<span>├── DockerFile</span><br>
<span>├── docker-entrypoint.sh</span><br>
<span>├── init_db.py   # A script to initialise the first user that go into the database using the .env</span><br>
<span>└── .dockerignore</span><br>

## Naming Conventions

- Variable: Are up to the developer.
 
- Functions: Are to match the regular expression ^[a-z_][a-z0-9_]*$.  // Which is just snake case

- Classes: camel case

## Formatting

If a method has three or more parameter than the parameters are to start on a new line. e.g:
```
func(
 parameter1,
 parameter2,
 parameter3,
 parameter3
)
```
If the developer uses json the same rules apply.
If the developer uses the HTTPresponse and HTTPException they must be formatted like:
```
raise HTTPException(
    status_code=400,
    detail="Could not verify PDF security. File rejected."
)  
```
The indents are tabs not spaces.

## Coding Languages

- Python