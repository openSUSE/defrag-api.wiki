Meeting notes, 25.09.21
===

- **Location:** https://meet.opensuse.org/defrag
- **Date:** Sep 25, 2021 16:93 PM (CEST)
- **Participants:**
    - Jens (karatekhd@opensuse.org)
    - Adrien (nycticorax@opensuse.org)
    - Onuralp Sezer (thunderbirdtr@fedoraproject.org)


## Packaging and containers
* It might make sense to contact the OBS team to allow internet access
* Agreed to build RPMs on OBS
* Agreed to build Containers from above mentioned RPMs

## Bots
* Onuralp has a template for async, modular Telegram bots
* Agreed on using Pyrogram for the Telegram bot

## Architecture
* Endpoints are gonna be seperated from the function gathering information
* Move all the endpoints to `/rest`
* Telegram bot is gonna be in `/telegram`
* Add used tools to README:
    * autopep8
    * pyright
    * Pipenv

:closed_book: Tasks
--

### Jens
- [ ] Grant Onuralp write access to the GitHub Repository
- [ ] Finish Containerbuilds and enable RPM builds again
- [ ] Update README

### Onuralp
- [ ] Upload base for Telegram bots to GitHub

### Adrien
- [ ] Refactoring on the API
- [ ] Commit Pipfile (remove it from .gitignore)


## Notes 
<!-- Other important details discussed during the meeting can be entered here. -->
