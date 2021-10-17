## Meeting 17th of October 2021

Present: Jens, Adrien

### Assigned these tasks

#### Deployment

#### Jens
- will get back to Bernhard to formally request the virtual machines we were promised 
- will set up Azure cloud web application containerized solution to deploy the appplication while we wait for SUSE's infra to accomodate the previous request and also to serve as a general B-plan

#### Adrien
- will create second redis cloud instance to distinguish between prod and test
- will refactor with `APIRouter` (https://fastapi.tiangolo.com/tutorial/bigger-applications/), probably removing the need for micro-managing imports

### Agreed to
- talk to Onuralp about 3.10 vs pypy;
    - the two are mutually exclusive as pypy is not compatible beyond Python ~3.7 
    - Adrien argues that since `defrag` is much more IO-bound than CPU-bound, using pypy offers a very marginal net gain in performance; he is instead of favour of moving to Python 3.10 for improving the legibility of the type annotations and of the general business logic; Jens agrees to some extent but wishes to have more inputs to make a decision
- retire Adrien's bot (O'SUSiE) to make room for openGM, after confirming the hypothesis that originality in the verification process matters as much as (if not more than) the type of input the verification requires 

### Miscellanea
- Can [uvloop](https://github.com/MagicStack/uvloop) speed up the Telegram bot, assuming pyrogram accepts to use it instead of the default asyncio event loop?