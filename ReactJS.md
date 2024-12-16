# **ReactJS in HuskyDining**

## Introduction to ReactJS
ReactJS is a popular JavaScript library for building user interfaces. It simplifies the development of scalable and interactive web applications by focusing on creating reusable UI components.  In the HuskyDining project, ReactJS served as the backbone of our frontend development, enabling us to create a responsive, dynamic, and user-friendly application.


## 1. Why We Chose ReactJS
After researching and comparing multiple frontend frameworks, our team evaluated the pros and cons of each option. We analyzed frameworks and different development methodologies such as Agile, Scrum,  Behavior-Driven Development (BDD), Svelte, Vue.js, and Waterfall methodology. Finally, we conducted a team vote using Microsoft Forms, where all members chose ReactJS as the preferred framework for the HuskyDining project.
ReactJS was selected as the primary frontend library for the HuskyDining application because of its numerous advantages:
- **Component-Based Architecture**:
  - React promotes modularity by breaking the UI into encapsulated components.
  - Each component manages its logic and can be reused across different parts of the application, simplifying the development process and ensuring consistency.
  - This approach is especially beneficial for large projects, as it makes the codebase more maintainable and scalable.

- **Virtual DOM**:
  - React uses a virtual representation of the DOM, allowing for efficient updates.
  - Improves performance by rendering only the components that have changed instead of the entire UI.
- **Strong Ecosystem**:
  - The React ecosystem oncludes extensive third-party libraries and tools for routing, state management, and styling.
  - In our application for example, we integrated React Router, context API, fetch API, and other third-party libraries.
- **Active Community Support**:
  - ReactJS's extensice community provides numerous tutorials, examples, and solutions to common issues. This support greatly sped up our development and troubleshooting processes.

---

## 2. Alternatives to ReactJS
While ReactJS was ultimately selected, we explored other frontend frameworks and libraries to ensure we made an informed decision. Below is a discussion of the main alternatives:

> 1. Vue.js

> Pros:

> Easy to learn with a gentle learning curve.

> Lightweight and optimized for small to medium-sized applications.

> Provides a flexible and reactive data-binding system.

> Cons:

> Smaller community compared to ReactJS.

> Limited scalability for larger projects.

> Why Not Chosen: While Vue.js is excellent for smaller projects, we felt it lacked the ecosystem and scalability needed for HuskyDining.

> 2. 

> Cons:

> Steeper learning curve compared to ReactJS.

> Heavier and slower in smaller applications.

> Why Not Chosen: Although Angular is powerful, its steep learning curve and overhead made it less suitable for our project timeline and goals.

> 3. Svelte

> Pros:

> Extremely lightweight with no virtual DOM overhead.

> Faster build times and optimized performance.

> Simpler syntax, leading to cleaner code.

> Cons:

> Smaller community and ecosystem.
> Limited tooling and third-party libraries.
> Why Not Chosen: Svelte’s limited ecosystem and lack of maturity compared to ReactJS made it a less viable choice for our project.

- Methodologies Explored: 

In addition to comparing frameworks, we evaluated popular development methodologies to determine the best approach for project execution:

> Scrum: Allowed for iterative development, flexibility, and frequent feedback, which aligned with our evolving project goals.

> Agile: Emphasized collaboration, adaptability, and rapid delivery of functional components.

> Waterfall: While systematic, its rigid structure was unsuitable for the dynamic requirements of HuskyDining.

> Behavior-Driven Development (BDD): Helped improve clarity and alignment with user needs through well-defined test scenarios.


Key Takeaways:

ReactJS struck the best balance between performance, learning curve, and ecosystem.
Vue.js was considered but lacked the scalability and ecosystem support needed for a growing project like HuskyDining.
Svelte offered great performance but lacked the maturity and tools required for a robust project.

By conducting this thorough evaluation and a team vote, we concluded that ReactJS would be the most effective choice for building the frontend of HuskyDining.

## 3. How ReactJS Works
ReactJS is a declarative JavaScript library that focuses on building user interfaces. Its key features include:
- **JSX**:
  - A syntax extension that allows developers to write HTML-like code directly within JavaScript.
  - It makes the code more readable and easier to debug, as the UI structure is defined directly within the JS file.
- **Components**:
  - Encapsulated, reusable pieces of UI logic. React allows the user to build a tree of components that represents the structure of the application.
  -  In HuskyDining, components like `Header.js` and `Footer.js` were central to the application’s layout.
- **State and Props**:
  - **State**: Manages local component data.
  - **Props**: Passed data from one component to another, facilitating communication between components.
- **Unidirectional Data Flow**:
  - React ensures predictable behavior by allowing data to flow in a single direction which makes the app predictable and easier to debug. 
- **React Hooks**:
  - Provides functionality such as state management (`useState`) and lifecycle control (`useEffect`).

---


## 3. How We Used ReactJS in HuskyDining
### a. Development Workflow

The frontend leverages Create React App as shown in our Home page and `README.md`
    - Scripts:
        - `npm install` to install all the dependencies listed in `package.json` which are required for our project; download and set up packages like `react`, `react-router-dom`.
        - `npm start` for development mode in frontend directory and real-time testing and debugging.
        - `npm run build` for preperation of production ready code.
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
    - `/menu` renders the Menu component, showcasing dining options.
    - `/request` renders the Request component, for requesting flex passes.
    - `/donation` renders the Donation component, for donating flex passes.
- Protected sensitive routes using a `PrivateRoute.js` component, ensuring only authenticated users can access certain features.teRoute` component, ensuring only authenticated users can access certain features.

### d. State Management
We used React's Context API to manage global states such as user authentication:
- **AuthContext**:
  - Stores the user’s authentication state.
  - Provides helper functions like `logout`, used in multiple components such as `LogourButton.js` and `PrivateRoute.js`

### e. Integration with Backend
- React’s `fetch API` was used to make HTTP requests to our `Node.js` backend.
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
  - **Solution**: Implemented `PrivateRoute.js` to restrict access to authenticated users.
- **Challenge**: Fetching and displaying large amounts of data (e.g., menus).
  - **Solution**: Used React hooks like `useEffect` to manage asynchronous data fetching efficiently and error handling.
- **Challenge**: Ensuring seamless navigation.
  - **Solution**: Used React Router for dynamic routing and navigation.

## 6. Conclusion
ReactJS played a critical role for building our HuskyDining application. Its component-based architecture, high performance, and flexibility allowed us to create a responsive and user-friendly interface that met our project requirements effectively. React’s ability to simplify complex state management and its seamless integration with backend services made it the perfect choice for our project.
