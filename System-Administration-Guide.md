## Installation
The recommended way for most individuals or small organizations to run Libriscan is on a Linux server with [Docker Compose](https://docs.docker.com/compose/). The server will need to have Python installed, and you'll also need to know the domain (or a subdomain) where you plan to access Libriscan.

In a Docker Compose setup, Libriscan will require three services: the Libriscan application itself, Libriscan's task queue Huey, and a reverse proxy to manage traffic. There are many options for the reverse proxy; if you don't have a preference we recommend [Caddy](https://caddyserver.com/). 

### Configuration

We provide a [sample Compose file](https://github.com/Crimson-Vision/Libriscan/blob/main/sample-config/compose.yaml) to use a starting point. Following these steps in a terminal or SSH client should get a working Libriscan system up and running.

1. SSH into your server as the user you will run Libriscan under, and navigate to your home directory with `cd ~`. (You will probably already be in that directory, but make sure.)
1. Copy the contents of the sample Compose file above to this location, as `compose.yml`. If necessary, edit the file and change the line `TZ=America/New_York` to use your local [time zone definition](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) instead. If you following our reference implementation, you do not need to make any other changes to this file.
1. Create a new directory to use for your system's persistant storage with `mkdir ~/appdata`. You can call the directory something other than `appdata`, just be sure to update the path as necessary in any of the provided config files. Note that it's also possible to use other directories outside your user's home folder, like something mounted in `/mnt` or `/opt` but Docker permissions may be difficult to manage in those cases.
1. Create a directory for Libriscan with: `mkdir ~/appdata/libriscan`.
1. In a Python interpreter (`python3` etc), generate a secure secret key and note the value:
  ```python
  import secrets
  print(secrets.token_urlsafe(64))
  ```
6. Create a .env file with `nano ~/appdata/libriscan/.env`. Add the following lines with the appropriate values:
  ```
  LB_ALLOWED_HOSTS = <your_host_domain>
  LB_TRUSTED_ORIGINS = <https://your_host_domain>
  LB_DEBUG = False
  LB_SECRET_KEY = <the key you generated in the last step>
  ```
  Note that LB_ALLOWED_HOSTS should have a value like "www.crimson-vision.tech", with no https:// prefix, but LB_TRUSTED_ORIGINS should include it like "https://www.crimson-vision.tech".

7. Copy the [sample Gunicorn config](https://github.com/Crimson-Vision/Libriscan/blob/stage/sample-config/gunicorn.conf.py) to `~/appdata/libriscan/gunicorn.conf.py`. You do not need to edit this file.
8. Create a directory for the Caddy config: `mkdir -p ~/appdata/caddy/caddy` (not a typo).
9. Copy the [sample Caddy config](https://github.com/Crimson-Vision/Libriscan/blob/stage/sample-config/Caddyfile) to `~/appdata/caddy/caddy/Caddyfile`. Edit the file to add a valid email address; Caddy will use it to register the system's SSL certificates for HTTPS.

### Post-Install Steps 
1. Run `docker compose up -d` to download the current versions of Caddy and Libriscan and run them as configured.
2. Once the containers are running, type `docker compose exec -ti libriscan bash`. This will connect you to a shell inside that container.
3. Run `./manage.py createsuperuser` and follow the steps to create your superuser account.
4. Run `./manage.py shell < setup_staff_group.py` to set up access for staff users within the admin page.

## Configuring Organizations

An Organization within Libriscan represents a real-world group that will work with the application, such as a library or museum. If you have multiple groups using the system, each one should have its own Organization record. Ultimately, every document within Libriscan must belong to an organization, and users are granted access to them through their specific user/organization roles.

You create and manage Organizations through Libriscan’s backend Admin interface. There are only a few fields to enter:

- Name: The full name of the organization
- Short Name: An abbreviated/initialized name for the organization. This is used to construct the URLs for the organization’s records, so each one must be unique. Each can be up to 10 characters long, and cannot contain whitespace.
- City and State: The organization’s location. As of v1.0, Libriscan does not support non-US locations; however, these fields are only for reference and have no functional impact.
- Primary: Indicates that this organization is responsible for hosting and managing the application. Only one organization in the system can be marked primary. More information below.
- Contact: An email address where users can reach the organization for support or other questions.

<img width="auto" alt="image" src="https://github.com/user-attachments/assets/7680f780-8a38-409c-bc1a-329454a2c27a" />

### Primary
The first organization you should configure in Libriscan is a primary organization. This will represent the organization that is responsible for maintaining the application and its infrastructure.

The primary organization can have collections and documents, such as when a library is hosting the application on its own, but the system does not require it. For example, if your instance of Libriscan is managed by a library consortium, that would be configured as the primary organization, and the individual libraries within the consortium would each have their own records. 

There’s not much functionality enabled in v1.0 by being the primary organization. Currently, it’s mainly used to provide a support contact for users when they encounter system-level issues.

## Cloud Service
Each organization will need to have a cloud service configured in order to extract text from images. As of v1.0, Libriscan only offers one functional service, [AWS Textract](https://aws.amazon.com/textract/). Additional providers could be implemented in the future.

### Word of Caution
Running Libriscan requires you to create and manage your own cloud service provider account. If your organization does not have much institutional experience with this, it's important to become familiar with how the provider handles access, security, and billing. 

Libriscan itself requires very minimal, low-risk privileges to operate, but securing your cloud account overall is especially important: a malicious actor who compromises an account can incur extremely high costs very quickly, and potentially gain access to other areas of your organizational infrastructure.

The Crimson Vision team cannot offer complete guidance here, but there are a few important things we highly recommend:
- Do not use the root account for day-to-day work. Use it to create new IAM accounts for individual staff and provision them with the access they need for their specific tasks, then avoid logging into it again unless you absolutely need to.
- Require multi-factor authentication for all users, with no exceptions. Hardware security tokens like [Yubikeys](https://www.yubico.com/) offer better security than one-time passwords (which are good) and SMS or email authentication (the least secure forms of MFA).
- Be careful about experimenting with new services. The provider will have a lot of services with free-tier offerings that look very interesting, but it's easy to forget you started running something until you're beyond the free-tier limits and get a monthly bill for it later. Be sure to terminate anything you create once you're no longer using it, and check your billing regularly afterwards to make sure you haven't missed anything.
- Set up billing alerts that will notify you if your account begins to incur charges beyond what you would expect from normal usage.
- Pay attention to any configuration recommendations the provider offers in the management console.
- Be sure you are receiving the billing and support emails that the provider sends, and they are not going to spam or an unmonitored inbox.

### Textract API Configuration

#### Create an API user
Navigate to AWS's IAM console and click into the Users section. Create a new one. This is not intended to be used directly by a human, so do _not_ grant it access to the management console.
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/22c80eee-ba4e-4595-9977-715b05adce61" />

#### Create a group to set permissions
On the next page of the wizard, leave the Permissions options as 'Add user to group'. Groups are a convenient way to manage permissions; you'll create one that can _only_ use Textract.

If this is the first time you've configured Textract access, click 'Create group'. Give the group a meaningful name, and search for the policy `AmazonTextractFullAccess`. Select this option and nothing else, and then click 'Create user group'.
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/aeaa8fa6-b5dd-44b6-93ad-3da6899f2953" />

Back on the Set Permissions page, select the Textract group and nothing else. Click next.
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/068f580a-75f6-4fdd-9235-7ae0343adc24" />

The Review step in the wizard should look basically like this. Click 'Create user' once you're satisfied.
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/b80f334b-95fe-43ef-ad7a-79bc14c25636" />

#### Create an API access key
On the Users page, click into the user you just created. In the Summary, you'll a section for Access keys, which is currently blank. Click 'Create access key'. (If AWS no longer looks like this, you can also find access keys under the Security Credentials tab.)
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/36129d75-5bbc-40fd-a0b1-801b1c8972cc" />

In the access key wizard, select the "Application running outside AWS" use case.
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/c8cad3b5-3f1d-423c-ae3b-692ad9c69bcb" />

Enter a description for the key. It should be descriptive enough that you can identify which key it is, where it's used, and what it allows, even if you only saw this description on its own. Then click 'Create access key'.
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/5c9e1b7e-9ad0-4abd-9e60-50a47b6eae9b" />

The key is composed of two pieces of data: the access key identifier, and its secret key. This step is the only time you will be able to see or download the secret. It's not a bad idea to save it locally but it does come with some risks; if your organization doesn't have a specific security policy for API keys, treat it as if it were a user ID and password to a sensitive business account.
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/7a4a7743-d77e-48bd-b1cb-163c0f1a393a" />

#### Add the key to a Cloud Service
In the Libriscan application's Admin site, navigate to the Cloud Services section and create a new record. Select the Organization you are configuring, and choose 'Amazon Web Services' as the service. Enter the access key as the Client ID, and the secret key as the Client Secret. Save the page.
<img width="auto" alt="image" src="https://github.com/user-attachments/assets/0b3e2e53-6c23-4dc9-ab36-da07abd6a33b" />
(Note that the key is not editable. If you need to change it in the future, you'll need to delete the cloud service record and add a new one for the organization.)

The organization is now configured to use Textract, and can extract text from page images in the frontend.

### Multi-tenant considerations

For multi-tenant installations (a central IT group hosting the application for multiple organizations), each organization could have their own account and follow these steps, or the IT group could manage a single account and its billing, and each organization has their own user. The Libriscan application will require each organization to have their own access key with the provider; anything else depends entirely on what will work best for you administratively. 

Note that only "staff" users will be able to set the cloud service on the Organization record, and in a multi-tenant installation the organization staff are likely to require the IT group to assist with that part regardless of who owns the cloud account.

## Backups
It's easiest to just back up the entire `~/appdata` directory, since it is only used for persistent file storage. If you need per-file backup targets, here are the critical configuration and business data locations:
- Docker: `compose.yaml`
- Libriscan: In `~/appdata/libriscan`, the `.env` file, `db.sqlite3`, `gunicorn.conf.py`, and any uploaded media files. 
- Caddy: `~/appdata/caddy/caddy/Caddyfile`
- Huey: `~/appdata/libriscan/task_queue.db`, though the impact of not backing this up is small.

Libriscan and Caddy have log files in their directories as well, which you may or may not choose to back up.

## Data Recovery
In a disaster recovery scenario that involves data loss or requires a rebuild/replacement of the Docker host server, take the following steps once the server has been stabilized:

1. Reinstall Docker and Docker Compose, if necessary
1. Restore the current backup of compose.yaml to its previous location (under the reference implementation, this is the operating user’s home directory)
1. Restore the current backup of the appdata directory to its previous location (again, this is the user home directory under the reference implementation)
  1. You might need to use `chown` to grant the operating user ownership of the restored files, for example if your backup/restore procedure preserves file permissions and the user in your new system has a different UID than in the old one.
1. Run the command `docker compose up -d` to download the images used in your Compose file and rebuild the system

These steps will recreate the Libriscan system with a data state as of your current backup. The Libriscan database file is found within the appdata volume, so no user creation or permissions management is necessary as it would be in a new installation.
This procedure is applicable in non-disaster scenarios as well, such as when migrating your Libriscan system to a new host server.

## User Administration
IT staff are responsible for onboarding/offboarding end users with their organizations. Individual IT staff working with Libriscan should have the "staff" setting checked on their user account, to grant access to the admin backend.

### Role Types and Permissions
A user must have a security role with an organization to see anything in its collection. There are three levels of access:
- **Archivist:** Full control over the organization's records. Archivists have a Ready for Review tab as well to track documents in that status. Only archivists can create or edit a collection or series.
- **Editor:** Can create and edit documents.
- **Guest:** View-only access to collections.

A user can only have one role at a time with each organization, but can have different roles in different organizations -- for example, someone can be an archivist at the APL and a guest at the BPL.

Security roles must be set in the admin backend by IT staff.

### How to Create a New User Account

Access the admin portal at `/admin`. 

1. From the Libriscan Admin dashboard, locate the BIBLIOS section in the left sidebar
2. Find Users in the list (it will be highlighted in yellow when selected)
3. Click the + Add button next to Users

#### Fill in User Details

On the "Add user" form, complete the following fields:

* First name
* Last name
* Email address (this will be their login)
* Set a password for the user. This is not a temporary password, so for security purposes it is recommended that you have the user initiate a password reset rather than providing the password to them.

#### User Status:

* Staff status: Check this box if the user should be able to log into the admin site. This will allow the user to create new users and manage other types of data.

#### Groups (Optional):

If the new user is part of the IT admin staff, it must have the “Libriscan Admin Staff” group assigned as well.
* Select the Libriscan Admin Staff group from the "Available groups" list
* Click the arrow button to move it to "Chosen groups"

### Add a User Role

At the bottom of the form, add any roles this user has.

1. Organization: Select the organization the user will be associated with (e.g., Amesbury Public Library)
1. Role: Select the appropriate role from the dropdown (e.g., Archivist, Editor)

#### Save the User

Click one of the save options:

* SAVE: Saves the user role and returns to the user roles list
* Save and add another: Saves and opens a new form to add another user role
* Save and continue editing: Saves and keeps the current form open

#### Additional Notes
* Multiple Roles: A single user can have multiple roles across different organizations. Simply repeat Step 3 to add additional user roles.
* Editing Users: To modify an existing user's information, go to the Users list and click the user's email address.
* Remove All Groups/Permissions: Use the "Remove all groups" or "Remove all user permissions" options to quickly clear selections.




