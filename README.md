# DevOps Buddy

Learn Git and GitHub through short lessons, then check what you remember with quizzes. [DevOps Buddy](https://devops-buddy.vercel.app/) tracks your progress so you can pick up where you left off.

![DevOps Buddy landing page with the learning and module shortcuts](docs/screenshots/home.png)

## Take your first lesson

1. Scroll down the home page to see the learning path. **Version Control** is the active module. The other modules are marked as coming soon.
2. Choose **Start Learning Free** and sign in with Google.
3. Open **Version Control** on the dashboard and start with **What is Version Control?**
4. Work through the lessons, take a quiz and review the summary. Open **Progress** to see how much you’ve completed.

## Where progress goes

The React client loads lesson content from `src/data/lessons.js`. The Express API handles Google sign-in, quiz submissions and progress updates. MongoDB stores the account and learning records.

![How the frontend, Express API and database fit together](screenshots/architecture-diagram.png)

## Run locally

Use Node.js 22.18 or newer, npm and MongoDB. Copy `backend/.env.example` to `backend/.env` and set `MONGODB_URI` and `JWT_SECRET`.

For sign-in, set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`. Use `http://localhost:5000/auth/google/callback` for both `GOOGLE_CALLBACK_URL` and the redirect URI on your Google OAuth client. Keep `SERVER_URL` at `http://localhost:5000` and `CLIENT_URL` at `http://localhost:3000`.

Start the API from the repository root.

```sh
cd backend
npm ci
npm run dev
```

In a second terminal at the repository root, start the frontend on the port configured above.

```sh
npm ci
npm run dev -- --port 3000
```

Open [localhost:3000](http://localhost:3000). The client uses port 5000 for the API on localhost. Set `VITE_BACKEND_URL` if you run the backend elsewhere.

| Directory | Command | Purpose |
| --- | --- | --- |
| Repository root | `npm run lint` | Check the client source with ESLint |
| Repository root | `npm run build` | Build the frontend in `dist/` |
| `backend/` | `npm test` | Run the Jest suite |
| `backend/` | `npm run test:coverage` | Report test coverage |

## Delivery pipeline

The [GitHub Actions runs](https://github.com/DevSudhanshuRanjan/devops-buddy/actions) show the build, test and deployment stages. See the [pipeline screenshot](screenshots/pipeline-success.png) and [Vercel deployment](screenshots/deployment-output.png) for an example.
