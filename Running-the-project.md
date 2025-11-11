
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

Change the following env vars OIDC_RP_CLIENT_ID, OIDC_RP_CLIENT_SECRET, SIGARRA_USERNAME, SIGARRA_PASSWORD.

```bash
OIDC_RP_CLIENT_ID=Ask the team for the value
OIDC_RP_CLIENT_SECRET=Ask the team for the value
SIGARRA_USERNAME=Your UP Number: ex 202208817
SIGARRA_PASSWORD=Your pass
```

### Make federated auth work
The steps for this are in [Federated authentication in development environment](https://github.com/NIAEFEUP/tts-fe/wiki/Federated-authentication-in-development-environment)
(we have already done steps 3 and 4 from that tutorial by changing the .env.dev)

### Seed the DB
To actually have the data that tts uses for courses, course units, classes, etc., you have to place a `database.db` file inside the folder `django/tts_be`. This file can be encountered in Google Drive through this [link](https://drive.google.com/drive/folders/17vEa8E6kUp3EiIO7f4zYzcua2g-zZKeP?usp=drive_link). This link is only accessible to NIAEFEUP members.

### Build Backend

```bash
docker compose build
```

### Run Backend
```bash
docker compose up
```

If all went well you should be able to access the website @ https://tts-dev.niaefeup.pt/planner

