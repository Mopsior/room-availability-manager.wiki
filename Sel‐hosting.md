<details>
<summary>Tech stack</summary>

For best performance and stability, use original versions of the stack:
- NodeJS `20.18.0`
- Firebase SDK `10.14.1`
- Next `14.2.15`
</details>

# How to self-host
1. First, **copy project** and **install all dependencies**.
```bash
npm install
```
2. **Create Firebase project** and **add web app** (without firebase hosting)
3. **Create `.env.production` file** [(based on `.env.example` file from repo)](https://github.com/Mopsior/room-availability-manager/blob/master/.env.example), **copy configuration** and **paste to `.env.production`** to corresponding variables.
```env
# fill without < and >
NEXT_PUBLIC_FIREBASE_API_KEY = <firebaseConfig.apiKey>
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN = <firebaseConfig.authDomain>
# etc...
```
For now, add values only to variables with `NEXT_CONFIG_` prefix.
4. Go to [Firebase AdminSDK](https://console.firebase.google.com/project/testo-9a187/settings/serviceaccounts/adminsdk) and **generate new private key**.<br>
5. **Copy this variables** from `.json` file and **paste into `.env.production`**:
```env
# fill without < and >
FIREBASE_TYPE = service_account # may change in the future, be sure to check it
FIREBASE_PROJECT_ID = <project_id>
FIREBASE_PRIVATE_KEY = <private key> # Copy private_key variable, not private_key_id
FIREBASE_CLIENT_EMAIL = <client_email>
```
<a name="build-and-start"></a>
6. **Build** and **start** project
```bash
npm run build &&
npm run start
```
7. Go through he setup process at [localhost:3000/setup](https://localhost:3000/setup)
> [!CAUTION]
> If in the setup process you'll change anything in any files, be sure tu [build your app again](#build-and-start)!