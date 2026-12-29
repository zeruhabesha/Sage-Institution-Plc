# Sage Institution web app

A web app for Sage Institution with a React front end and an Express API. It covers students, courses, attendance, grades and the library.

## Features

- Student accounts and course records
- Attendance and grades
- Library and blog
- Admin area

## Built with

React, Express, MongoDB (Mongoose), JSON Web Tokens

## Getting started

You need Node.js and a local MongoDB server. The API connects to the address in `Back-End/conn.js`.

Start the API (port 5000):

```bash
git clone https://github.com/zeruhabesha/Sage-Institution-Plc.git
cd Sage-Institution-Plc/Back-End
npm install
node server.js
```

Then start the front end in a second terminal:

```bash
cd Sage-Institution-Plc/Front-End
npm install
npm start
```

## Project structure

| Path | Contents |
| --- | --- |
| `Front-End/` | React front end |
| `Back-End/` | Express API |
| `Back-End/models/` | Database models |
| `Back-End/routes/` | API routes |

## Related

- [sage](https://github.com/zeruhabesha/sage): an earlier front end
