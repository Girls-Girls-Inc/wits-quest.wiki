## How to Create a Development Database

### Prerequisites
Create a [Supabase account](https://supabase.com/).

### Creating a Project
1. Create a new project in Supabase:
<img width="367" height="238" alt="image" src="https://github.com/user-attachments/assets/6cbfb822-5c4d-4309-b717-60caf402f55c" />
  
2. Select Connect to get your Supabase credentials:
<img width="571" height="128" alt="image" src="https://github.com/user-attachments/assets/df7f72b1-ca59-4ed4-ab57-92a9b7776aa1" />
  
3. Go to Table Editor and create the following tables in your database:
  
![supabase-schema-pnqidfbfwiwsieysgowz](https://github.com/user-attachments/assets/5b83091c-fb1c-4192-b1c2-525828c15206)


Alternatively, you can use the SQL editor with the following [commands](https://github.com/Girls-Girls-Inc/wits-quest/wiki/Database-SQL-Commands):

<img width="155" height="383" alt="image" src="https://github.com/user-attachments/assets/3f7aca1b-e50f-4d45-b8cb-b98d24ee3527" />
  
4. Select App Frameworks with the following selected:
    - Framework: React
    - Using: Vite
    - With supabase-js
<img width="767" height="371" alt="image" src="https://github.com/user-attachments/assets/862dd9ff-af8c-474d-afb6-76df0ce43077" />  

Use this to create your `.env` file in [How to create a Development API](https://github.com/Girls-Girls-Inc/wits-quest/wiki/Development-Guide/_edit#how-to-create-a-development-api) and [How to create a Development Site](https://github.com/Girls-Girls-Inc/wits-quest/wiki/Development-Guide/_edit#how-to-create-a-development-site).


## How to create a Development API
Create a `.env` file in the `backend/` directory:
```
SUPABASE_URL=<your Supabase URL>
SUPABASE_SERVICE_ROLE_KEY=<your Supabase Anonymous Key>
WEB_URL=http://localhost:3000
SYSTEM_USER_ID=<your ThriftFinders Bearer Token>
```

Your folder structure should look like this.
```
wits-quest/
├── app.js
├── backend
    └── .env
├── eslint.config.mjs
├── frontend
├── node_modules
├── package-lock.json
├── package.json
└── src
```

The following command should launch the API Server for you:
```
npm run serve
```

## How to create a Development Site
### Prerequisites

Ensure the following software is installed:

- [Node.js (version 18 or higher)](https://nodejs.org/)
- npm (Node Package Manager)

### Clone the Repository

```bash
git clone git@github.com:Girls-Girls-Inc/wits-quest.git
cd const-arch-app
```

### Copy the environment file
Create a `.env` in the `frontend/` directory, formatted as follows:
```
VITE_SUPABASE_URL=<your Supabase URL>
VITE_SUPABASE_ANON_KEY=<your Supabase Anonymous Key>
VITE_WEB_URL=http://localhost:3000
VITE_GOOGLE_MAPS_API_KEY=<your Google Maps Key>
```

Your folder structure should look like this.
```
wits-quest/
├── app.js
├── backend
├── eslint.config.mjs
├── frontend
    └── .env
├── node_modules
├── package-lock.json
├── package.json
└── src
```

### Start the Server

This command installs all required dependencies and starts the server:

```bash
npm run serve
```

You should see the following output:

```yaml
Server Listening on PORT: 3000
```

Then, navigate to the application in your browser:

```
http://localhost:3000
```