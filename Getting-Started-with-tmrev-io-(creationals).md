# Getting Started with tmrev-io
tmrev-io is the frontend repository for the [tmrev.io](tmrev.io) website



## Things you'll need to get started

* Firebase Account
* TMDB API key

### Cloning the repo
1. Open the [tmrev-io repo](https://github.com/tmrev/tmrev.io)
2. Click the `Code` button and copy the `HTTPS` url
3. Open your terminal and navigate to the desired directory  
4. `git clone https://github.com/tmrev/tmrev.io.git`

### Firebase

**Creating a Project**
1. Goto the [firebase console page](https://console.firebase.google.com/)
2. Fill out a name for the project (It can be anything you'd like) and accept both checkboxes
3. Opted out of google analytics then continue with creation 

**Creating a web app**
1. Click the `code` icon under the "Get started by adding Firebase to your app" text
2. Enter a name for the `web app` (do **not** check firebase hosting) then register app
3. Make note of the `firebaseConfig` object

**Create firbaseConfig**
1. Navigate to the `config` folder in the tmrev.io project
2. Create a file named `firebaseConfig.ts`
3. You're file should look like this 
```
const firebaseConfig = {
  apiKey: '',
  appId: '',
  authDomain: '',
  messagingSenderId: '',
  projectId: '',
  storageBucket: '',
};

export default firebaseConfig;

```

with your information filled in accordingly. 


**Getting Auth Config**
1. Navigate to back your firebase project `Project Settings > Service Account`
2. Click the "Generate new private key"
3. A JSON file should have downloaded to your computer 
4. Make note of its contents

**Creating .env.local**
1. In the root directory create a `.env.local` local file
2. You're file should end up looking like this 
```

#firebase auth
NEXT_PUBLIC_PRIVATE_KEY='{"privateKey": "-----BEGIN PRIVATE KEY----- ... ------END PRIVATE KEY-----\n"}'
NEXT_PUBLIC_CLIENT_EMAIL=""
NEXT_PUBLIC_PROJECT_ID=""

# the movie database
NEXT_PUBLIC_TMDB_API_KEY=""
TMDB_API_KEY=""
TMDB_API_URL="https://api.themoviedb.org/3/"


# api
TMREV_API="http://localhost:8080"
NEXT_PUBLIC_TMREV_API="http://localhost:8080"

# firebase config
NEXT_PUBLIC_API_KEY=""
NEXT_PUBLIC_APP_ID=""
NEXT_PUBLIC_AUTH_DOMAIN=""
NEXT_PUBLIC_MESSAGING_SENDER_ID=""
NEXT_PUBLIC_PROJECT_ID=""
NEXT_PUBLIC_STORAGE_BUCKET=""

```
3. Make sure to replace the `privateKey` value with your firebase private key
4. Make sure to fill in the `CLIENT_EMAIL` and `PROJECT_ID` from the downloaded JSON file
5. Fill in all of the firebase config env variables from your firebase project settings under the general tab. Scroll to the bottom of the page you should see the rest of the variables.


That completes set up for the **Firebase** section

### TMDB API
[TMDB](https://www.themoviedb.org/?language=en-US) is a 3rd party api that TMREV uses for movie data.
You will need to create an account for this section

1. Navigate to the API [section](https://www.themoviedb.org/settings/api)
2. Follow the sets to receive you're own API key (The information you fill out doesn't matter)
3. added you're keys to the "the movie database" section of the `.env.local` file


This should mark the completion of the creational set up for tmrev.io