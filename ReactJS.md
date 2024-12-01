# **ReactJS in HuskyDining**

## Introduction to ReactJS
ReactJS is a popular JavaScript library for building user interfaces. It focuses on creating reusable UI components, making it ideal for scalable and interactive web applications like HuskyDining.

## 1. Why We Chose ReactJS
ReactJS was selected as the primary frontend library for the HuskyDining application because of its numerous advantages:
- **Component-Based Architecture**:
  - Simplifies the development process by allowing code reuse across the application.
  - Promotes modularity, making the codebase easier to maintain and scale.
- **Virtual DOM**:
  - Improves performance by rendering only the components that have changed instead of the entire UI.
- **Strong Ecosystem**:
  - Includes extensive third-party libraries and tools for routing, state management, and styling.
- **Active Community Support**:
  - A wealth of tutorials, documentation, and forums are available for troubleshooting and development support.

---

## 2. How ReactJS Works
ReactJS is a declarative JavaScript library that focuses on building user interfaces. Key features include:
- **JSX**:
  - A syntax extension that allows developers to write HTML-like code directly within JavaScript.
- **Components**:
  - Encapsulated, reusable pieces of UI logic. React allows you to build a tree of components that represents the structure of the application.
- **State and Props**:
  - **State**: Manages local component data.
  - **Props**: Passes data between components.
- **Unidirectional Data Flow**:
  - Ensures predictable behavior by allowing data to flow in a single direction.
- **React Hooks**:
  - Provides functionality such as state management (`useState`) and lifecycle control (`useEffect`).

---


## 3. How We Used ReactJS in HuskyDining
### a. Development Workflow
The frontend leverages Create React App as shown in our Home page and `README.md` and in addition we used
* Scripts:
- `npm install` to install all the dependencies required for our project; download and set up packages like `react`, `react-router-dom`.
- `npm start` for development mode in frontend directory.
- `npm run build` for production ready code.
### b. Core Features and Components
1. **`Header.js`**:
   - Provides navigation links (e.g., Home, Menu, Request, Donate) using `react-router-dom`.
   - Includes a search bar and sign-in button for user convenience.
2. **`Footer.js`**:
   - Displays a consistent footer across all pages with dynamic copyright information.
3. **`LogoutButton.js`**:
   - Utilizes the `useContext` hook to access the `AuthContext`
   - Calls the logout function to manage user sessions dynamically
4. **`PrivateRoute.js`**:
   - Ensures secure routing by verifying user authentication status.
   - Redirects unauthenticated users to the login page using `Navigate` from React Router.

### c. Routing and Navigation
React Router enabled seamless navigation across the app:
- Routes were defined in `App.js`, linking components like `Home`, `Menu`, `Request`, and `Donation`.
    - `/menu` renders the Menu component.
    - `/request` renders the Request component.
    - `/donation` renders the Donation component.
- Protected sensitive routes using a `PrivateRoute.js` component, ensuring only authenticated users can access certain features.teRoute` component, ensuring only authenticated users can access certain features.

### d. State Management
We used React's Context API to manage global states such as user authentication:
- **AuthContext**:
  - Stores the user’s authentication state.
  - Provides helper functions like `logout`, used in multiple components such as `LogourButton.js` and `PrivateRoute.js`

### e. Integration with Backend
- React’s `fetch` was used to make HTTP requests to our Node.js backend.
- Proxy configuration in `package.json` allowed us to bypass CORS during development.

### f. Styling
- Inline styling was used for quick adjustments, while CSS classes provided consistency.
- The navigation bar and footer were styled to adhere to the app's design guidelines.

---


## 4. ReactJS Advantages for HuskyDining
ReactJS provided several advantages that made it ideal for this project:
- **Performance**:
  - The Virtual DOM ensured high responsiveness even with dynamic data updates.
- **Scalability**:
  - The component-based structure allowed for the addition of new features with minimal changes to existing code.
- **Maintainability**:
  - Reusable components reduced duplication, and Context API simplified state management.
- **Developer Efficiency**:
  - Features like hot reloading and extensive documentation accelerated development.

## 5. Challenges and Solutions
- **Challenge**: Protecting routes for authenticated users.
  - **Solution**: Implemented `PrivateRoute` to restrict access.
- **Challenge**: Fetching and displaying large amounts of data (e.g., menus).
  - **Solution**: Used React hooks like `useEffect` to manage asynchronous data fetching efficiently.
- **Challenge**: Ensuring seamless navigation.
  - **Solution**: Used React Router for dynamic routing and navigation.

## 6. Conclusion
ReactJS proved to be an indispensable tool for building our HuskyDining application. Its component-based architecture, high performance, and flexibility allowed us to create a responsive and user-friendly interface that met our project requirements effectively.
