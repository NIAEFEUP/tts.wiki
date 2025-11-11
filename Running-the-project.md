
In this page you will be able to find extensive details in order for being able to run the project as well as some other explanations about the structure itself and environment variables.

## Running the Frontend

`cp .env.example .env`

Change the following env variables VITE_APP_SEMESTER and VITE_APP_BACKEND_URL, if you are using this for the first semester and with the backend running locally use the following values:

```bash
VITE_APP_SEMESTER=1
VITE_APP_BACKEND_URL=https://tts-dev.niaefeup.pt/api
```


### If you are running this on `WSL` make sure that the formats are of LF instead of CRLF.

You can build the frontend either with docker or directly with npm both are fine choose the one you prefer.
#### Docker

If you look into the [docker-compose.yaml](https://github.com/NIAEFEUP/tts-fe/blob/develop/docker-compose.yaml) you will be able to see that there are two containers, the development one (*which you will use*) and the production one.

In order to run with docker you should do the following commands:

1. `./build.sh dev`

2. `./dev.sh`

If you have any trouble running the script it is likely due to permissions try:

```bash
chmod u+x ./dev.sh
```
#### Baremetal with npm

1. `npm install`

2. `npm run dev`


### Access the frontend

After running the frontend you can acess it at:
```bash
http://localhost:3100/
```

## Running the Backend

### Create your .env.dev

```bash
cd django/
cp .env.example .env.dev
```

Change the following env vars SIGARRA_USERNAME, SIGARRA_PASSWORD.

```bash
SIGARRA_USERNAME=Your UP Number: ex 202208218
SIGARRA_PASSWORD=Your pass
```
If you don’t plan to use federated authentication, you don’t need to set `OIDC_RP_CLIENT_ID` or `OIDC_RP_CLIENT_SECRET`.  
Simply set:

```bash
FEDERATED_AUTH=0
```


If you want to use federated authentication set the following vars and do the next step 
```
FEDERATED_AUTH=1
OIDC_RP_CLIENT_ID=Ask the team for the value
OIDC_RP_CLIENT_SECRET=Ask the team for the value
```


### Make federated auth work
The steps for this are in [Federated authentication in development environment](https://github.com/NIAEFEUP/tts-fe/wiki/Federated-authentication-in-development-environment)
(we have already done steps 3 and 4 from that tutorial by changing the .env.dev)


### Seed the DB
To actually have the data that tts uses for courses, course units, classes, etc., you have to place a `database.db` file inside the folder `django/tts_be`. This file can be encountered in Google Drive through this [link](https://drive.google.com/drive/folders/17vEa8E6kUp3EiIO7f4zYzcua2g-zZKeP?usp=drive_link). This link is only accessible to NIAEFEUP members, however if you are an UP student you can run [uporto-schedule-scrapper](https://github.com/NIAEFEUP/uporto-schedule-scrapper) and generate your own `database.db`.


### Build Backend

```bash
docker compose build
```

### Run Backend
```bash
docker compose up
# or
./scripts/exec.sh
```

If all went well you should be able to access the website @ https://tts-dev.niaefeup.pt/planner

### Marketplace Scripts

Some scripts are included to create and modify data relative to Exchange. These are present in the folder `/scripts/marketplace/` and they behave as described below:

- `mock_data.sh` - Populates the database with mock data for the marketplace exchange, as well as defines the current exchange admin to the user with the mechanography number specified in the command-line argument (`./mock_data.sh 202300001` sets the user with number `202300001` as the admin). The exchanges that are filled in respect only the course units of the 1st semester of the 3rd year at L.EIC. It is recommended to login as a 3rd year student to use these values (for example, using the `change_login.sh` script, using the number `202405731` or any of the ones commented in the `mock_data.sql` file).
> [!WARNING]
> This script will erase your current values in multiple tables, including `marketplace_exchange` and `direct_exchange`. Please verify if the current rows can be erased before executing the script.
- `change_login.sh` - Changes the mechanography number to the one specified as a command-line argument (`./change_login.sh 202300001` sets the logged in user number to 202300001). To work properly, you must have already logged in with federated authentication. After using the script, this change will persist between logins, and to reset, you need to delete the tuple present in the table `auth_user` of the database.
