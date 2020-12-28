# Running the application
### Prerequisites

These are the prerequisites required to run this application.

- Nodejs
- npm
- mongo-uri

### Installation

1. Clone the Manthan repository form github

```sh
  git clone https://github.com/Manthan933/Manthan.git
  cd Manthan
```

2. Get the mongo-uri from [MongoDB-Atlas](https://www.mongodb.com/cloud/atlas) and create .env file in server ( refer [.env.example](server/.env.example) )

3. To run the application in development server

```sh
  cd server
  npm install
  nodemon
```
```sh
  cd client
  npm install
  npm start
```