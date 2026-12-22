# Connectify

A full-stack MERN social media app: sign up, share text and image posts, follow people, like posts and generate images with AI right from your feed.

![React](https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-4-764ABC?logo=redux&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express_4-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_6-47A248?logo=mongodb&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-images-3448C5?logo=cloudinary&logoColor=white)

> An improved, responsive version of this project lives in [Connectify-2.0](https://github.com/Ritikpcl/Connectify-2.0).

## Features

- **Authentication**: register and log in with username and password. Passwords are hashed with bcrypt and sessions use JWT.
- **Posts**: create text or image posts, delete your own posts, and like or unlike any post.
- **Timeline**: your feed merges your own posts with posts from people you follow (MongoDB `$lookup` aggregation), newest first.
- **Social graph**: follow or unfollow users, see follower, following and post counts, and browse "People you may know".
- **User search**: live search by username, first name or last name.
- **Profiles**: edit profile info (status, lives in, works at) and upload profile and cover pictures.
- **Image uploads**: images are uploaded through the API (Multer) and stored on Cloudinary.
- **AI image generation**: enter a prompt, generate an image through a RapidAPI image-synthesis API and share it as a post.
- **Persistent session**: Redux state is saved to `localStorage`, so a refresh keeps you logged in.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 17, Redux 4 + Redux Thunk, React Router 6, Mantine 4 (modals), Axios, Unicons |
| Backend | Node.js, Express 4, Mongoose 6, JSON Web Token, bcrypt, Multer, Cloudinary SDK |
| Database | MongoDB |
| Deployment | Vercel (`server/vercel.json`) |

## Project structure

```
Connectify/
├── client/                 # React app (Create React App)
│   ├── public/
│   └── src/
│       ├── actions/        # Redux thunks (auth, posts, user, upload)
│       ├── api/            # Axios request modules
│       ├── components/     # Post, PostShare, ProfileCard, FollowersCard, ImageGenerate, ...
│       ├── pages/          # Auth, Home, Profile
│       ├── reducers/       # authReducer, postReducer
│       └── store/          # Redux store with localStorage persistence
└── server/                 # Express REST API
    ├── controllers/        # Auth, User, Post logic
    ├── middleware/         # JWT auth middleware
    ├── models/             # User and Post Mongoose schemas
    ├── routes/             # /auth, /user, /posts, /upload
    └── index.js
```

## Getting started

### Prerequisites

- Node.js 16+ and npm
- A MongoDB database (local or MongoDB Atlas)
- A Cloudinary account (for image uploads)
- A RapidAPI key (optional, only for AI image generation)

### 1. Clone

```bash
git clone https://github.com/Ritikpcl/Connectify.git
cd Connectify
```

### 2. Environment variables

Create `server/.env`:

| Variable | Description |
| --- | --- |
| `PORT` | Port for the API. Use `5000`, because the client calls `http://localhost:5000` |
| `MONGODB_CONNECTION` | MongoDB connection string |
| `JWTKEY` | Secret used to sign JWTs |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

Create `client/.env` (optional):

| Variable | Description |
| --- | --- |
| `REACT_APP_RAPID_API_KEY` | RapidAPI key for the AI image generator |

### 3. Run the backend

```bash
cd server
npm install
npm start          # nodemon index.js
```

### 4. Run the frontend

```bash
cd client
npm install
npm start          # http://localhost:3000
```

## API endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/auth/register` | Register a new user and return a JWT |
| POST | `/auth/login` | Log in and return a JWT |
| GET | `/user` | List all users |
| GET | `/user/:id` | Get a user's profile |
| GET | `/user/search/:query` | Search users by username or name |
| PUT | `/user/:id` | Update your profile (auth) |
| DELETE | `/user/:id` | Delete a user (auth) |
| PATCH | `/user/follow/:id` | Follow a user (auth) |
| PATCH | `/user/unfollow/:id` | Unfollow a user (auth) |
| POST | `/posts` | Create a post |
| GET | `/posts/:id` | Get a post |
| PUT | `/posts/:id` | Update your post |
| DELETE | `/posts/:id` | Delete your post |
| PUT | `/posts/:id/like` | Like or unlike a post |
| GET | `/posts/:id/timeline` | Timeline for a user: own posts plus posts from people they follow |
| POST | `/upload` | Upload an image (multipart field `file`) to Cloudinary and return its URL |

## Future improvements

- Protect all post routes with the JWT middleware and derive the user from the token instead of the request body.
- Read the API base URL from an environment variable (done in [Connectify-2.0](https://github.com/Ritikpcl/Connectify-2.0)).
- Add comments and real notifications. The icons are already in the UI.

## Author

**Ritik Panchal**: [GitHub](https://github.com/Ritikpcl) · [LinkedIn](https://www.linkedin.com/in/ritik-panchal-9444b0240/)
