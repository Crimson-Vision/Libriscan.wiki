#### Initial setup
1. Install Python
2. Install your choice of Python/Django IDE (VS Code, PyCharm, etc)
3. Add an [SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to your GitHub account
4. Create a new project folder on your dev machine,
5. Add a venv to the folder and activate it
6. Clone this repo
7. Install the packages we're using with: `pip install -r requirements.txt`
8. Copy .env.sample to .env and update its vars
9. Create a new feature branch and start coding

#### Helpful startup commands
- `./manage.py createsuperuser`: Set up an initial superuser to use for yourself
- `./manage.py loaddata orgs consortiums memberships`: Installs some test data
- `./manage.py runserver`: Run a development server on your machine, accessible at localhost:8000
- `docker exec -ti libriscan bash`: Enter a terminal on a running Libriscan Docker container


