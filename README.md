### 🗄️ Database (MongoDB)

This project saves all reports into **MongoDB**.

- Local setup:
  - Install MongoDB
  - Start it: `mongod --dbpath /your/db/path`
  - Server connects to: `mongodb://localhost:27017/dparDB`

- Cloud setup:
  - Create a free [MongoDB Atlas](https://www.mongodb.com/atlas) account
  - Get connection string, e.g.:
    ```
    mongodb+srv://<username>:<password>@cluster0.mongodb.net/dparDB
    ```
  - Set it as environment variable `MONGO_URI` in Render/Heroku/Railway.
