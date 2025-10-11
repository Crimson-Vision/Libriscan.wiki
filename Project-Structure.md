A Django app has a few different components, but is basically a 'project', which handles system/server config, and one or more 'apps' that handle the business logic. The file structure can get a little confusing because in small projects like this, you end up with a bunch of directories with the same names. Here's what and where the main components live.

```
Libriscan/              <-- project root
├─ .github/             <-- Github actions
├─ libriscan/           <-- Django root
│  ├─ biblios/          <-- app (data structure/business logic/routing)
│  ├─ libriscan/        <-- project (Django system config)
│  │  └─ .env           <-- environmental variables
│  ├─ db.sqlite3        <-- db file when using sqlite3
│  ├─ Dockerfile        <-- build instructions for Docker image
│  ├─ entrypoint.sh     <-- run script used by Docker
│  ├─ manage.py         <-- Django admin script
│  └─ requirements.txt  <-- runtime dependencies
├─ .gitignore
├─ CONTRIBUTING.md
└─ README.md
```
The `biblios` directory is our main app, and any code related to libraries/consortiums, users, collections, documents, etc. will be here. The name "biblios" isn't meaningful except as a namespace. I chose it because it would be less confusing than something like 'library' or 'collection'.

We may end up wanting a second app for the text extraction service, TBD.

### INSTALLED_APPS
This is a list in settings.py of additional apps used by the `libriscan` project. Many are just for core Django functionality like the admin page or sessions. Here are the additional ones we've added and what they're used for:

|App|Purpose|
|-----|------|
|localflavor|Adds some localization features; specifically, the USStateField and list of states we're using on the Organization model|
|whitenoise|Improved static file serving/caching|
|django_htmx|Gives a template tag to insert HTMX into the templates, and middleware that lets adds HTMX info to the request|
|rules|The django-rules app. Used for our RBAC|
|biblios|Our custom application|
|huey.contrib.djhuey|Integration with Huey for background processing|
|simple_history|Audit history|

