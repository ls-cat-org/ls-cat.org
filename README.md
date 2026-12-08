# Installation
Before running the installer script, you must first obtain a valid TLS
certificate for ls-cat.org from the LS-CAT administrator.

Once you have a valid TLS certificate, please install ls-cat.org by cloning this
repository and running the installer script as shown below:
```
cd /var/www
git clone <this repo>
cd <the clone>/install
sudo ./install.sh
```

# Updating the Production Environment
This repository currently runs on ile (accessible through SSH via its private address: ile.ls-cat.net).

To pull the latest version of the website into production from the git
repository, please run the following commands:
```
ssh ile.ls-cat.net
cd /var/www/ls-cat.org
sudo git pull
cd install
sudo ./install.sh
```

Note: The installer script installs or updates system-wide dependencies and
modifies /etc/apache2, then restarts Apache. If other sites are running on the
same host under Apache, any currently-open sessions with a client will be
disconnected, requiring the user to refresh their browser session.

# Contributing
Please read the following document for LS-CAT's rules before making a commit:
https://docs.google.com/document/d/19kHNF1ftZzzbU9xP23YgZaCSBp3vcEQdH6kL8HE0L4k/edit?usp=drive_link

Good, working, tested changes should then be pushed from the local machine into
the github repo, and then pulled from the github repo onto the production
server.

For development, install.sh copies assets to /var/www and installs the
necessary dependencies. Please run the following command to perform first-time
setup:
```
cd install
sudo ./install.sh
```

Upon making changes, apply them to the running apache2 server by running
update.sh as follows:
```
cd install
sudo ./update.sh
```

# Site design (2026 redesign)
Every page still pulls in `header.html` and `trailer.html` with server-side
includes, so the shared header, navigation and footer are edited in one place.
All styling is in `assets/css/site.css`; pages should not need inline styles.
The old `all.css` and `ls-cat.css` are no longer linked from the header.

Day-to-day edits:
- `assets/html/status.html`: the beamline status tiles on the home page.
  Use the class `is-ok`, `is-commissioning` or `is-offline` on each tile.
- `assets/html/news.html`: the "What's new" cards on the home page, newest
  first. The first card (`card card-feature`) gets the large dark panel.
- `assets/html/logotable.html`: member logos (home, About and Members pages).

Fonts (IBM Plex Sans and Mono) are self-hosted in `assets/woff2/` under the
SIL Open Font License (`assets/txt/IBM-Plex-OFL.txt`), so the site needs no
outside font service.

To preview locally with includes resolved, run `python3 preview_server.py`
from the repo root and open http://localhost:8000/.

## Editing in Dreamweaver
Define the site with the repo's `assets/` folder as the local root and
`http://localhost:8000/` (the preview server) as the testing server, then use
Live View. Design View alone cannot follow the Apache rewrite rules, so images
and the stylesheet only appear in Live View or a browser.
