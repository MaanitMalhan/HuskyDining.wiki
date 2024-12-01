
# **Routing and Navigation in HuskyDining**

Routing and navigation are critical components of our HuskyDining application, ensuring users can seamlessly move between different parts of the platform. Both the frontend (ReactJS) and backend (Node.js/Express) have been designed to handle routing efficiently, enabling dynamic content rendering and secure API management. 

---

## **1. Frontend Routing and Navigation**

### **1.1 React Router for Client-Side Navigation**
The HuskyDining frontend uses **React Router** to implement client-side routing. React Router allows the application to navigate between pages without refreshing the browser, creating a faster and smoother user experience.

#### **Routes Defined in App.js**
The main application routes are declared in `App.js` using React Router's `<Routes>` and `<Route>` components.

```javascript
import { BrowserRouter as Router, Route, Routes } from 'react-router-dom';

function App() {
  return (
    <Router>
      <Routes>
        <Route path="/" element={<Home />} />          // Home Page
        <Route path="/menu" element={<Menu />} />      // Menu Page
        <Route path="/request" element={<Request />} /> // Request Page
        <Route path="/donation" element={<Donation />} /> // Donation Page
      </Routes>
    </Router>
  );
}
```

### **1.2 Key Features of Frontend Routing**
1. **Declarative Navigation**  
   - Each route specifies a `path` and the corresponding component to render.
   - For example, navigating to `/menu` loads the `Menu` component, displaying the dining hall menus.

2. **Component-Based Design**  
   - Pages like `Home`, `Menu`, and `Donation` are React components encapsulating specific features, allowing easy scaling and maintenance.

3. **Dynamic Navigation Links**
   - The `Header.js` component provides a navigation bar with links to these routes:
     ```javascript
     <nav>
       <Link to="/">Home</Link>
       <Link to="/menu">Menu</Link>
       <Link to="/request">Request</Link>
       <Link to="/donation">Donate</Link>
     </nav>
     ```
   - These links ensure users can navigate across pages without reloading the app.

4. **Protected Routes**
   - The `PrivateRoute.js` component restricts access to sensitive routes:
     ```javascript
     import { Navigate } from 'react-router-dom';

     const PrivateRoute = ({ children }) => {
       const { user } = useContext(AuthContext); // Authentication context
       return user ? children : <Navigate to="/login" />;
     };
     ```
   - Only authenticated users can access certain routes, such as a dashboard or donation page.

5. **Fallback Handling**
   - A fallback route (e.g., `404 Page Not Found`) can be added to handle undefined paths:
     ```javascript
     <Route path="*" element={<NotFound />} />
     ```

---

### **1.3 Navigation Enhancements**
1. **Breadcrumbs:**  
   Breadcrumb navigation can be implemented to provide better context for users on deeper routes. For instance, navigating to a specific dining hall page might show breadcrumbs like:
   ```
   Home > Menu > Dining Hall A
   ```

2. **Active Links:**  
   Active link styling (using `NavLink` instead of `Link`) can visually indicate the current page:
   ```javascript
   <NavLink to="/menu" activeClassName="active">Menu</NavLink>
   ```

3. **Dynamic Routes:**  
   Dynamic routes can handle pages that depend on parameters, such as:
   ```javascript
   <Route path="/menu/:diningHallId" element={<DiningHallMenu />} />
   ```
   Here, `diningHallId` represents a specific dining hall passed as a parameter.

---

## **2. Backend Routing**

The backend, built with Node.js and Express, provides RESTful APIs for the frontend to fetch or send data. Each route corresponds to a specific operation, such as retrieving data from the database or updating user information.

### **2.1 RESTful API Design**
Routes in `app.js` handle different HTTP methods (GET, POST, PUT, DELETE) to perform CRUD operations.

Each method serves a distinct purpose in managing resources:

> * GET: retrieves data from the server.
     - In our app we used this to fetch a list of students or a specific student's details
>   * POST: adds new resources to the server.
     - In our app we used this to add a new student to the database
>   * PUT: updates existing resources.
     - In our app we used this to modify the points or flex passes for a student
>   * DELETE: removes resources from the server.
     - In our app we used this to delete a student record based on their `peoplesoft` ID

#### **Examples of API Endpoints**
1. **Retrieve All Students**
   ```javascript
   app.get('/students', async (req, res) => {
       const students = await getStudents();
       res.send(students);
   });
   ```
   - The frontend can fetch this endpoint to display a list of students.

2. **Retrieve a Specific Student**
   ```javascript
   app.get('/students/:peoplesoft', async (req, res) => {
       const student = await getStudent(req.params.peoplesoft);
       res.send(student);
   });
   ```
   - The `:peoplesoft` parameter dynamically handles student IDs, enabling flexibility.

3. **Add a New Student**
   ```javascript
   app.post('/students', async (req, res) => {
       const newStudentId = await addStudent(req.body);
       res.status(201).json({ message: 'Student added successfully', id: newStudentId });
   });
   ```

4. **Delete a Student**
   ```javascript
   app.delete('/students/:peoplesoft', async (req, res) => {
       const result = await deleteStudent(req.params.peoplesoft);
       res.json({ message: 'Student deleted successfully' });
   });
   ```

### **2.2 Middleware in Routing**
Middleware functions are integrated into the routing process to handle tasks like:
- **Error Handling:** Captures and processes errors for consistent responses.
- **JSON Parsing:** Ensures request bodies are parsed correctly for POST/PUT methods.
- **Authentication:** Verifies user credentials before allowing access to sensitive routes.

---

### **2.3 Routing Enhancements**
1. **Versioning:**  
   Use API versioning to ensure backward compatibility as the application evolves. For instance:
   ```
   /api/v1/students
   /api/v2/students
   ```

2. **Parameterized Queries:**  
   Dynamic routes like `/menu/:diningHallId` could be matched to retrieve menus for specific dining halls.


---

## **3. Coordination Between Frontend and Backend**

Routing and navigation work cohesively between the frontend and backend:
- **Frontend Initiates Requests:** React components call backend API endpoints based on user actions (e.g., navigating to `/menu` triggers a request to `/students` or `/menu` APIs).
- **Backend Responds:** The backend processes these requests, fetches or updates data in the database, and sends appropriate responses.
- **Dynamic Data Handling:** The frontend dynamically updates its state or components based on the backend's response, ensuring a seamless experience.

---

## **4. Conclusion**

Routing and navigation are pivotal to our HuskyDining application, as it enables dynamic page rendering on the frontend and efficient data management on the backend. By leveraging tools like React Router for frontend navigation and Express for backend routing, the application ensures a smooth and user-friendly experience. Future enhancements such as breadcrumbs, API versioning, and dynamic routes will further improve functionality and scalability. 
