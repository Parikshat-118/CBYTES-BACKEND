# CBytes contact API

The CBytes course website sends enquiries to this Express service. The service accepts a name, email address, and message and saves them in MongoDB using Mongoose. [Companion frontend](https://github.com/Parikshat-118/CBYTES-FRONTEND)

## Run locally

Start MongoDB and install the Node.js dependencies from the repository root.

```sh
npm ci
```

Create a local `.env` file with the connection settings for your database.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/cbytes
PORT=3000
```

Run `node server.js` and wait for the database connection message. The entry point is [server.js](server.js).

## Try a contact submission

Send a JSON body to `POST http://localhost:3000/api/contact` with the header `Content-Type: application/json`.

```json
{"name":"Demo Student","email":"student@example.com","message":"Where can I find the curriculum?"}
```

A successful write returns HTTP 200 and the text `Success`. To try it through the website, point the form in the frontend’s `contact.html` at this local endpoint.
