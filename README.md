# MyOrganization

**A team workspace web app on the MERN stack.** People sign in with Google, join an organization, and share an org chart, a calendar of events, sticky notes and real-time chat.

> Team final project for Northeastern University's INFO 6150 web development course (Spring 2021).

## Features

| Feature | How it's built |
| --- | --- |
| Google sign-in | `react-google-login` on the client. The server verifies the ID token with `google-auth-library` on protected API routes ([`server/api/middleware/Oauth.js`](server/api/middleware/Oauth.js)). |
| Organizations | Create an organization. Nodemailer emails its organization ID to the address it was registered with. |
| Org chart | Interactive hierarchy rendered with `d3-org-chart` |
| Calendar | Drag-and-drop calendar of events (`react-big-calendar`), backed by the events API |
| Sticky notes | Personal notes stored per user |
| Chat | Real-time conversations over Socket.IO, with contacts and conversation list |

```mermaid
flowchart TD
    subgraph web["React web app (Redux store)"]
        app["App"] --> login["Login: Google sign-in"]
        login --> dash["Dashboard"]
        dash --> nav["Navigation"]
        dash --> profile["UserProfile"]
        dash --> notes["StickyNotes"]
        dash --> chat["Chat"]
        chat --> contacts["Contacts"]
        chat --> convs["Conversations"]
        dash --> cal["Calendar"]
        cal --> evf["EventForm"]
        dash --> org["OrgChart"]
        org --> tree["OrgChartTree (d3-org-chart)"]
    end

    web <-->|"REST + Google ID token"| api["Express API<br/>controllers, services, models"]
    web <-->|"Socket.IO: send-message"| api
    api --> mongo[("MongoDB")]
    api -->|"verify ID token"| google[["Google Identity"]]
    api -->|"organization email"| mail[["Gmail via Nodemailer"]]
```

## Architecture

| Layer | Stack |
| --- | --- |
| [`webapp`](webapp) | React 17 · Redux · React Context · SCSS · Socket.IO client |
| [`server`](server) | Node.js · Express REST API (controllers → services → Mongoose models) · Socket.IO · Babel |
| Data | MongoDB: users, organizations, events, sticky notes, conversations |

## Running locally

Prerequisites: Node.js, npm and a local MongoDB on port 27017.

```bash
git clone https://github.com/nareshagrawal/MyOrganization.git
cd MyOrganization
```

**API** (http://localhost:8081):

```bash
cd server
npm install
export CLIENTID=<google-oauth-client-id>        # to verify Google ID tokens
export GMAILID=<sender-gmail-address>           # for organization emails
export GMAILPASS=<gmail-app-password>
npm run watch:dev                               # or: npm run dev / npm run prod
```

**Web app** (http://localhost:3000):

```bash
cd webapp
npm install
npm start
```

Create `webapp/src/apiGoogleconfig.json` (git-ignored) containing `{ "clientId": "<google-oauth-client-id>" }`, and add `http://localhost:3000` as an authorized JavaScript origin for that client in Google Cloud.

No secrets are committed. The server reads them from environment variables. The Google OAuth *client ID* is a public identifier by design.

## Tech stack

React · Redux · SCSS · Node.js · Express · MongoDB (Mongoose) · Socket.IO · Google Identity · Nodemailer · d3-org-chart

## License

[MIT](LICENSE)
