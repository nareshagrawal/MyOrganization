# INFO-6150

## Frontend

### Objective

Create a Myorganization react application

### Technology Stack

- React
- HTML
- SCSS
- JavaScript

### Prerequisites

- Node.js
- npm
- IDE

### Running application locally

- Navigate to webapp folder

```
$ cd webapp
$ npm install
$ npm start
```

The application should be running and listening for HTTP requests on port 3000 on localhost.
http://localhost:3000/

### Component Architecture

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
