# **Error Handling in HuskyDining**

Error handling is a fundamental aspect of any application, ensuring the system can gracefully manage unexpected scenarios without compromising stability, security, or user experience. In the HuskyDining application, both the frontend and backend implement strategies to handle errors effectively, keeping users informed while supporting developers in identifying and resolving issues.

---

## **1. Importance of Error Handling**

Error handling serves multiple critical purposes in the HuskyDining app:

1. **Stability**  
   Prevents crashes caused by unhandled exceptions, ensuring the application remains operational for other users even when an error occurs.

2. **Security**  
   Protects sensitive information by avoiding the exposure of internal details, such as database queries or server configurations, in error messages.

3. **User Experience**  
   Provides meaningful feedback to users, guiding them to correct issues (e.g., "Invalid input format" or "Resource not found") rather than leaving them confused by cryptic technical messages.

4. **Debugging and Monitoring**  
   Logs detailed error information for developers, allowing efficient troubleshooting and maintenance.

---

## **2. Error Handling in the Backend**

The HuskyDining backend, built with Node.js and Express, incorporates error-handling mechanisms at various levels:

### **2.1 Centralized Error Middleware**
A centralized error-handling middleware in `app.js` ensures consistent responses to unexpected errors:

```javascript
app.use((err, req, res, next) => {
    console.error(err.stack); // Log the error stack trace for debugging
    res.status(500).json({ message: 'Something broke!', error: err.message });
});
```

This middleware performs several key functions:
- **Logs Errors:** Captures the error stack trace for developer debugging.
- **Responds to Users:** Sends a generic error message (`Something broke!`) to users while exposing detailed error information (`err.message`) only in development environments.
- **Maintains Consistency:** Ensures all unhandled errors are processed uniformly.

---

### **2.2 Route-Specific Error Handling**
Each API route includes its own error-handling logic to manage common scenarios, such as invalid inputs or database failures.

#### **Example: Adding a New Student**
In the `/students` POST route, potential errors include missing required fields or database constraint violations (e.g., duplicate `netid`). These errors are caught and passed to the middleware:

```javascript
app.post('/students', async (req, res, next) => {
    try {
        const { netid, name, points, flex_passes } = req.body;
        const newStudentId = await addStudent({ netid, name, points, flex_passes });
        res.status(201).json({ message: 'Student added successfully', id: newStudentId });
    } catch (err) {
        next(err); // Forward error to centralized middleware
    }
});
```
---

### **2.3 Error Scenarios in HuskyDining**
Some common error scenarios in the backend include:
1. **Resource Not Found:**  
   For example, attempting to fetch a student with a nonexistent `peoplesoft` ID:
   ```javascript
   app.get('/students/:peoplesoft', async (req, res, next) => {
       try {
           const student = await getStudent(req.params.peoplesoft);
           if (!student) {
               return res.status(404).json({ error: 'Student not found' });
           }
           res.send(student);
       } catch (err) {
           next(err);
       }
   });
   ```


## **3. Error Handling in the Frontend**

The HuskyDining frontend, built with ReactJS, complements backend error handling by managing errors at the user interface level.

* React components like Menu.js and Request.js can incorporate API calls with error handling.

* The fetch API provides the flexibility to manage success and failure scenarios, updating the UI accordingly.

- Both `SignUp.js` and `Login.js` handle errors during form submission when interacting with the backend. 

- The Request.js file demonstrates robust error handling when fetching user data

## **3.1. General Frontend Practices**

1. Display user-friendly errors:
* Errors are shown as alerts, modals, or inline messages to help users understand the issue.
   - Example: "Invalid email or password" during login.

2. Fallback UI
* Components display fallback messages when data cannot be loaded.
   - Example: "Unable to load user data. Please try again later."

3. Logging for Developers:
* Console logs capture detailed error information to support debugging.



## **4. Conclusion**

Error handling is a key component of HuskyDining's reliability and user satisfaction. By implementing strategies across the frontend and backend, the application ensures stability, security, and a smooth user experience. On the frontend, user-friendly error messages and fallback UI elements enhance the experience by guiding users through issues. By integrating centralized middleware and route-specific error logic in the backend, the system provides consistent and meaningful responses to users while providing developers with detailed logs for debugging.

---