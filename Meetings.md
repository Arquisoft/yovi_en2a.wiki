# Meeting 1 [27/01/2026]
## Duration:
15min

## Location:
Class L-15 during class hour

## Participants:
- Jaime Alonso Fernández
- Pelayo Pérez Cueto
- Ana Calleja Ramón
- David García Weiss
- Matías Valle Trapiella

## Register:
### Tasks Done:
We started investigating the different approaches toward the development of the system and how to approach as well as discussing different alternatives for DDBB.
### Actions To Do:
We have yet to decide, though discussed for a bit, whether if to segregate development into frontend and backend with assigned developers towards each front or to have everyone doing a bit of everything.
### Agreements:
By the moment we have agreed to use firebase as our DDBB.


# Meeting 2 [03/02/2026]
## Duration:
30min

## Location:
Class L-15 during class hour

## Participants:
- Jaime Alonso Fernández
- Pelayo Pérez Cueto
- Ana Calleja Ramón
- David García Weiss
- Matías Valle Trapiella

## Register:
### Tasks Done:
Deployment of a prototype of the documentation. 
### Actions To Do:
- Develop the front-end
* Login 
* Game mode selection
* Display
> * Game display
> * Leaderboard/End of game
> * Tutorial of the game
> * Timer

- Start the deployment via Vercel
- Initit progress on the bot IA (normal difficulty, not random)
### Agreements:

# Meeting 3 [10/02/2026]
## Duration:
30min

## Location:
Class L-15 during class hour

## Participants:
- Jaime Alonso Fernández
- Pelayo Pérez Cueto
- Ana Calleja Ramón
- David García Weiss
- Matías Valle Trapiella

## Register:
### Tasks Done:
First deployement of the application in Azure.
Assignation of the documentation.
### Actions To Do:
- Do the first version of the documentation
- Develop the front-end
* Finish Login 
* Game mode selection
* Display
> * Game display
> * Leaderboard/End of game
> * Tutorial of the game
> * Timer

- Start the deployment via Vercel
- Initit progress on the bot IA (normal difficulty, not random)
### Agreements:

# Meeting 4 [17/02/2026]
## Duration:
1 hour

## Location:
Class L-15 during class hour

## Participants:
- Jaime Alonso Fernández
- Pelayo Pérez Cueto
- Ana Calleja Ramón
- David García Weiss
- Matías Valle Trapiella

## Register:
### Tasks Done:
First Sprint revision -> Documentation v_0.1 and First Deployment of the app on Azure.
### Actions To Do:
- Create the FireBase database
- Connect the database with the game
- Connect the game + database with the frontened
- Create a new bot strategy
- Implement level of difficulty for the bots
- Fullfill 70 % of the mandatory requirements for the next sprint

### Agreements:
To structure the application, we will use a hexagonal architecture. We'll host the frontend and game engine on Azure and use Firebase for the database, using the 'Ports and Adapters' pattern to bridge the two cloud platforms. Also we considered to use kubernetes in a more advanced project phase in order to orchestrate our microservices, manage container lifecycles, and seamlessly handle the communication between our Azure-hosted logic and the Firebase data layer.

# Meeting 5 [24/02/2026]
| **Special note:** Colleague David García Weiss had abandoned the assignment and as so, the group.
## Duration:
30 min

## Location:
Class L-15 during class hour

## Participants:
- Jaime Alonso Fernández
- Pelayo Pérez Cueto
- Ana Calleja Ramón
- Matías Valle Trapiella

## Register:
### Tasks Done:
Groupal revision of the Login Window and discussion and agreement in the global project architecture.
### Actions To Do:
- Create the FireBase database
- Connect the database with the game
- Connect the game + database with the frontened
- Create a new bot strategy
- Implement level of difficulty for the bots
- Fullfill 70 % of the mandatory requirements for the next sprint

### Agreements:
We have finally agreed to stay with express rather thsn using springboot and we will be using bootstraps for the visual components.

# Meeting 6 [03/03/2026]
## Duration:
30 min

## Location:
Class L-15 during class hour

## Participants:
- Jaime Alonso Fernández
- Pelayo Pérez Cueto
- Ana Calleja Ramón
- Matías Valle Trapiella

## Register:
### Tasks Done:
Revision of the progress of the login window and the game interface as well as discussion of the progress of the gameManager microservice
### Actions To Do:
- Connect the game + backend with the frontend
- Continue to create a new bot strategy
- Implement level of difficulty for the bots
- Fullfill 70 % of the mandatory requirements for the next sprint

### Agreements:
To use Redis to cache the ongoing matches for quick and easy access.

# Meeting 8 [17/03/2026]
## Duration:
30 min

## Location:
Class L-15 during class hour

## Participants:
- Jaime Alonso Fernández
- Pelayo Pérez Cueto
- Ana Calleja Ramón
- Matías Valle Trapiella

## Register:
### Tasks Done:
Relaunch azure deployment due to issue with cloud service.

### Actions To Do:
- Fix Deployment
- Update Documentation
- Apply e2e
- Branch cleanup
- Frontend adaptability
- new Gamemode 
- Multiplayer

### Agreements:
To finish doc updating and deployment fix for the next week. Also start checking Frontend adaptability.