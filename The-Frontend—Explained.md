All the files for the front-end are present in the `client` folder. Below are the steps to follow to get the front-end running on your local system.

### Prerequisites
To get a React app running on your system, you will need [Node >= 14.0.0 and npm >= 5.6](https://nodejs.org/en/) installed. It is a fairly easy task, as outlined on their website.

### Installation
Fire up a terminal window and follow these steps
- If you are not already in the `client` folder, move into the `client` folder with `cd client`
- Run `npm install` to install all the required packages. The packages are automatically installed from your `package.json` file. Any warnings can be safely left alone unless you know how to fix them.

### Environment Variables
- The front-end uses four environment variables as outlined in the `.example.env` file in the `src` directory. 

- To get it functional on your system, create a `.env` file in `src` directory and paste the environment variables with their corresponding values.

### Seeing it live
- Once the packages are installed and the environment variables are set up, you are ready to go. 
- Run `npm start` in the terminal and it will start the frontend on port 3000. Type `http://localhost:3000` in your browser to see the front-end in action.