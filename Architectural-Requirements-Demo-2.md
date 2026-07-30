## Architectural Patterns

We are using a 3-layer architecture consisting the presentation layer, the business layer, Data access layer. 
The presentation layer is the user interface. 
The business layer is where the API is kept and the logic of the backend is kept.
The Data access layer is where the data is kept. 

This allows for us to scale up any single layer when demanded of us. It also allows for the layer to be easily swapped out.
## Design Patterns

We are using a template method design pattern for the analyse of the Media Analysis Services. This allows for reusable code and the ease of adding a new service for a new media type in the future since the process is control in the parent class and the order of operation is preserved for all the child classes.

## Constraint
The team was limited to $50/month and had to prioritise open-source software.

## Architecture diagram

<img width="989" height="1420" alt="Architecture" src="https://github.com/user-attachments/assets/d1f1c10d-f3d0-471f-9f80-7cab4c91911e" />

## Mapping Quality Requirements to Architectural Decisions

| Quality Requirement| Architectural Decision |  
|----|----|
|  NF1.2: Role based access to ensure only authorised users can access sensitive information.  |  We use JWT to pass the role of the user to the backend where it is validated and then the endpoint checks if the user if authorised to use it |

#  [[Technology Requirements| Technology Requirements Demo 2]]


