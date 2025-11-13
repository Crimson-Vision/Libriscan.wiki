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

Keep in mind that there are two processes that need to run for the app to fully function: the normal Django server (the runserver command or Gunicorn) and the background task processor, Huey. The Django server will mostly work without Huey, but things like the text extraction won't happen until you start Huey alongside it.

#### Helpful startup commands
- `./manage.py createsuperuser`: Set up an initial superuser to use for yourself
- `./manage.py loaddata orgs consortiums memberships`: Installs some test data
- `./manage.py runserver`: Run a development server on your machine, accessible at localhost:8000
- `./manage.py run_huey`: Run the task processor
- `docker exec -ti libriscan bash`: Enter a terminal on a running Libriscan Docker container


#### Docker via Linux server
Here's how to set up a Libriscan instance running on a bare server. These instructions are specific to EC2 but can be generalized to a physical machine or other cloud provider.
- Create the server instance.
  - Use any instance type; recommendation would be to use an amd64 architecture and select a cheap Graviton type like t3g.
  - Select encryption on the storage volume.
  - The usual security: public access to 80/443, allow access on 22 to your IP if you intend to use an SSH client
- Create a public static IP address via Elastic IP, and associate it with the instance
- Connect via SSH or EC2 Instance Connect
- From the terminal, run the following commands:
```bash
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo sed -i 's/$releasever/9/g' /etc/yum.repos.d/docker-ce.repo
sudo dnf -y install docker-ce
sudo systemctl enable --now docker
sudo usermod -a -G docker ec2-user
```
- Log out of the terminal, and reconnect. 
- Run the command `docker ps`. You should see a table of running Docker containers, which currently will be empty.
- In your home directory, set up the config files:
  - `nano compose.yaml`, and copy the contents of the [sample Compose file](https://github.com/Crimson-Vision/Libriscan/blob/main/sample-config/compose.yaml).
    - The sample file uses the _crimson-vision/libriscan:main_ image by default, which is the latest production release. If you want the current stage/testing branch instead, change _:main_ to _:stage_.
    - The volumes for each service need to look for their host directors in the user's home directory, or you'll get permission errors. Make sure that instead of `/opt/appdata/xyz`, each service mounts a volume from `- ~/appdata/xyz` instead.
  - `mkdir -p appdata/libriscan`
  - In a Python interpreter (`python3` etc), generate a secure secret key:
  ```python
  import secrets
  print(secrets.token_urlsafe(64))
  ```
  - `nano appdata/libriscan/.env`, and add the following lines:
  ```
  LB_ALLOWED_HOSTS = <your_host_domain>
  LB_TRUSTED_ORIGINS = <https://your_host_domain>
  LB_DEBUG = False
  LB_SECRET_KEY = <the key you generated in the last step>
  ```
  - `mkdir -p appdata/caddy/caddy`
  - `nano appdata/caddy/caddy/Caddyfile`, and copy the contents of the sample Caddyfile. Update the domain as required.
  - `nano appdata/libriscan/gunicorn.conf.py` and copy the sample Gunicorn config
- run `docker compose up -d`
- Once the containers are running, type `docker compose exec -ti libriscan bash` to enter that container.
- `./manage.py createsuperuser` to create your superuser account.
- `./manage.py shell < setup_staff_group.py` to grant access to the data within the admin page.
- When you want to update your containers to their current version, run `docker compose pull` and then `docker compose up -d` again.
