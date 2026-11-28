# Citizen Reporter

Citizen Reporter is a community-focused reporting application designed to make it easier for citizens to document and report issues affecting their communities.

The application provides a straightforward reporting interface where users can select an issue category, describe the situation, and specify its location. Submitted reports are displayed dynamically, while the dashboard provides an overview of the total number of reports received.

## Screenshots

Screenshots of the application will be added here to demonstrate its interface, features, and overall user experience.

### Dashboard

![Dashboard](screenshots/dashboard.png)

### Report Form

![Report Form](screenshots/report-form.png)

### Reports List

![Reports List](screenshots/reports-list.png)

## Features

- **Dashboard Overview:** Displays the total number of submitted reports.
- **Issue Reporting:** Allows citizens to report community-related issues.
- **Multiple Categories:** Supports Road, Crime, Power, Water, and Fire reports.
- **Dynamic Report Display:** Displays submitted reports without refreshing the page.
- **Submission Confirmation:** Provides visual feedback after successful form submission.
- **Form Validation:** Ensures required information is provided before submission.
- **Responsive Design:** Adapts to different screen sizes.
- **Cordova Integration:** Supports development for mobile platforms through Apache Cordova.

## Technologies Used

- HTML5
- CSS3
- TypeScript
- Apache Cordova

## Project Structure

```text
Citizen-Reporter/
│
├── index.html
│
├── css/
│   └── index.css
│
├── js/
│   └── app.js
│
└── README.md
```

## Getting Started

### Prerequisites

Ensure you have the following installed:

- Node.js and npm
- A modern web browser
- Visual Studio Code or another code editor
- Apache Cordova (for mobile development)

### Installation

1. Clone the repository:

```bash
git clone <https://github.com/Bisshy/Citizen-Report-App.git>
```

2. Navigate to the project directory:

```bash
cd Citizen-Reporter
```

3. Open the project in your preferred code editor.

4. Launch `index.html` using the Live Server extension in Visual Studio Code.

### Running with Cordova

To run the application on Android using Cordova:

```bash
cordova platform add android
cordova run android
```

Ensure the Android development environment and required dependencies are configured.

## Live Demo

Explore the application:

[View Live Demo](http://citizen-reporter-tawny.vercel.app/)

## How to Use

1. Open the application.
2. Navigate to the Report an Issue section.
3. Select the category of the issue.
4. Enter a detailed description.
5. Provide the location of the incident.
6. Submit the report.
7. View the confirmation notification.
8. Navigate to the Reports section to view submitted reports.

## Current Implementation

The current version focuses on the frontend implementation and includes form submission, dynamic report rendering, dashboard updates, and user feedback.

Reports are currently stored in application memory. As a result, submitted reports are not retained when the application is refreshed or restarted.

## Future Development

Planned improvements include:

- Backend development using Node.js and Express.js.
- MongoDB integration for persistent data storage.
- User authentication and authorization.
- Report editing and deletion.
- Image uploads for supporting evidence.
- GPS-based location detection.
- Report status tracking.
- Administrative dashboard for managing submitted reports.

## Project Status

Currently under development.

## License

This project is intended for learning and development purposes.
