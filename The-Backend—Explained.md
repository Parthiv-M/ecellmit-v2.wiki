All the files for the backend are present in the `backend` folder. Below are the steps to follow to get the backend running on your local system.

## Prerequisites
To get the NodeJS server running on your system, you will need [Node >= 14.0.0 and npm >= 5.6](https://nodejs.org/en/) installed. It is a fairly easy task, as outlined on their website.

## Installation

Fire up a terminal window and follow these steps

- If you are not already in the `backend` folder, move into the `backend` folder with `cd backend`
- Run `npm install` to install all the required packages. The packages are automatically installed from your `package.json` file. Any warnings can be safely left alone unless you know how to fix them.

## Environment Variables
The backend uses one environment variable for the MongoDB database as outlined in the .example.env file in the `/backend` directory [here](https://github.com/Parthiv-M/ecellmit-v2/blob/dc6871a622118e9152440dbc2f82ac9a7e19e97a/backend/.example.env). Copy it into a `.env` file and paste the connection URI for your MongoDB database. Setup the schemas with dummy data in accordance with the required schemas shown [here](https://github.com/Parthiv-M/ecellmit-v2/tree/master/backend/schema)

## Deployment
This version of the website has the backend deployed on Vercel by means of a project configuration file `vercel.json` present in the `backend` folder. Find the `vercel.json` file [here](https://github.com/Parthiv-M/ecellmit-v2/blob/ed5a0616a61cf90070c8d4b665312e1a823f19d7/backend/vercel.json). For more details on this, refer the official documentation [here](https://vercel.com/docs/project-configuration)

## Seeing it live
- Once the packages are installed and the environment variables are set up, you are ready to go.
- Run npm start in the terminal and it will start the backend on port `3001`. Keep `http://localhost:3001` as your server URL in the front-end to make requests to the local backend.  