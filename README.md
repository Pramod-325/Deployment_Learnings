# Deployment Learnings:
## Frontend:
1. vite server proxy is for development only, doesn't work on deployment
2. Adding latest node engine in package.json if azure doesn't support:
    ```js
    //package.json
    "engines": {
        "node": ">=22.0.0"
    },
    ```
3. Adding staticwebapp.config.json to root folder of Vite
    ```js
    {
        "routes": [
        {
        "route": "/api/*", 
        "rewrite": "https://Backend-UR-Domain/api/*"
        }
    ],
        "navigationFallback": {
            "rewrite": "/index.html",
            "exclude": ["*.{css,scss,js,png,gif,ico,jpg,svg}", "/api/*"]
        }
    }
    ```
4. To include credentials in every fetch so that backend can access cookies
5. If environment variables using `import.meta.VITE_variable` or by using any common state variable doesn't work, try hardcoding backend url, but make the backend robust to handle unauthorised request.
6. In GitHub/any deployment pipeline keep the output folder to `dist` instead of default `build` folder

## Backend:
(Frontend 2nd point also applies here)
1. set cors to frontend static app URL
2. set cookie/header options correctly !!!
    ```js
    const options = {
        httpOnly: true, // only server can modify the cookies
        secure: process.env.NODE_ENV === 'production',
        sameSite: 'None', // 'Node' because frontend and backend are deployed using different branches else use 'Strict'
        path: '/',
        expires: new Date(Date.now() + 3600000) // 60 mins
    };
    ```
3. Express app example:
    ```js
    app.set('trust proxy', true); // to be used when deploying and using NGNIX kind of proxy server
    app.use(helmet());
    app.use(express.json({ limit: "50mb" }));
    app.use(express.urlencoded({ extended: true, limit: "50mb" }));

    app.use(cors({
        origin: 'https://Frontend-URL-Domain',
        credentials: true // important so that cookies can be accessed
    }));
    ```
4. Path URLs conflicts to be checked (ex: Linux uses '/' but Windows uses '\')
5. Environment variables must be set prior before starting the server (Reverify production vs deployment ones)
6. Not to forget setting server starting command/scripts. ex: `npm start` in the server configuration
7. Remove any hardcoded or logging values that could expose the server internals
