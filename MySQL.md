
# MySQL

## What is MySQL
MySQL is a popular open-source relational database management system (RDBMS) that uses Structured Query Language (SQL) for managing and manipulating data. Developed and maintained by Oracle Corporation, MySQL is known for its reliability, scalability, and ease of use. It supports multi-user access and is commonly used to power web applications, data storage solutions, and analytics platforms.

**Key Features:**
- ACID Compliance: Ensures data reliability and consistency.
- Cross-platform Compatibility: Runs on various operating systems like Windows, macOS, Linux, and Unix.
- Scalability: Handles small applications as well as large-scale enterprise solutions.
- Community and Enterprise Editions: The community edition is free, while the enterprise version includes advanced features and support.

## Uses of MySQL
### 1. **Web Development**  
- MySQL is a cornerstone of the LAMP stack (Linux, Apache, MySQL, PHP/Perl/Python) and is widely used to store and manage data for websites.  
- Powers content management systems (CMS) like WordPress, Joomla, and Drupal.  

### 2. **Data Storage for Applications**  
- MySQL serves as the backend for applications requiring a structured and scalable database.  
- Frequently used in e-commerce platforms, customer management systems, and social media applications.  

### 3. **Business Intelligence and Reporting**  
- MySQL supports complex queries for generating reports and analyzing business data.  
- It integrates with BI tools like Tableau and Power BI for visualization and insights.  

### 4. **Cloud-based Applications**  
- MySQL is supported by major cloud providers such as AWS (Amazon RDS), Google Cloud (Cloud SQL), and Microsoft Azure (Database for MySQL), making it ideal for scalable, cloud-native applications.  

### 5. **Data Warehousing**  
- MySQL is used in data warehousing solutions to aggregate and manage data for analysis and reporting.  

### 6. **Mobile and Embedded Systems**  
- Lightweight and flexible, MySQL can be integrated into mobile apps or embedded into software solutions.  

### 7. **Scalable Distributed Systems**  
- Large enterprises use MySQL for distributed systems, utilizing replication, sharding, and clustering to scale horizontally.  


## How we are utilizing MySQL
In this project, MySQL serves as the primary database system for managing user data, dining hall reviews, and JWT-based authentication. These functionalities are organized across separate databases, each containing the required tables and schemas for their specific purposes.

# User Data
User data consists of First Name, Last Name, PeopleSoft (ID), NetID (unique login username), Flex Passes, and Points. Flex passes and points are a form of currency that can be used to purchase food. Flex passes can be used to give access to dining halls for people without a Meal Plan and small meal bundles at Cafes and Fast Food. Points are an alternative currency that cane be used at cafes and certain retail stores. 

```sql
CREATE TABLE IF NOT EXISTS students (
    peoplesoft INT NOT NULL AUTO_INCREMENT,
    netid VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    points INT DEFAULT 0,
    flex_passes INT DEFAULT 0,
    PRIMARY KEY (peoplesoft)
);
```
## Structure
- **peoplesoft:** Auto-incremented primary key for
- **netid:** unique login ID
- **password:** password of user (not hashed due to testing purposes)
- **name:** full name of student
- **points and flex_passes:** virtual currency, defaulting to 0

## Fake Data Generation
We first needed to have a large amount of fake data of students to be able to test the functionality of the Web App. We used a simple script coded in Python to generate this data using a JSON of first and last names found at https://github.com/dominictarr/random-name/tree/master. 

**Key Features:**
1. Data Sources: JSON files containing first and last names are used as input for generating realistic student names. This approach allows for dynamic name combinations, resulting in a diverse dataset that mirrors actual user scenarios.
2. NetID Generation:
    - The script generates unique NetIDs for students by combining parts of their names and a random five-digit number.
    - To ensure uniqueness, a set (generated_netids) tracks all previously generated NetIDs, avoiding duplication. 
3. Batch Data Insertion: 
    - The script accumulates multiple records in a list (val) and inserts them into the database using executemany. This technique minimizes the overhead of repeated database queries and speeds up data insertion.
    - Each record includes: unique NetID, full name, default values for "points" (200) and "flex passes" (40).
4. Scalability: By looping n times, the script can generate an arbitrary number of student records, allowing testing of any size to ensure stability and safety. Testing with large datasets ensures the application can handle high user volumes efficiently.

```python
with open('data/first_names.json') as first, open('data/last_names.json') as last:
    data_first = json.load(first)
    data_last = json.load(last)
    
    n_first = len(data_first)
    n_last = len(data_last)
    query = "INSERT INTO students (netid, name, points, flex_passes) VALUES (%s, %s, %s, %s)"
    val = []
    generated_netids = set()
```

Here we create a query for the table and set to contain all netids to prevent duplicates
```python
for _ in range(n):  
    first_name = data_first[randint(0, n_first - 1)]
    last_name = data_last[randint(0, n_last - 1)]
    full_name = f"{first_name} {last_name}"
    netid = ''
    
    # Generate unique netid
    while True:
      random_digits = f"{randint(10000, 99999)}"  # 5 random digits
      netid = f"{first_name[:2].lower()}{last_name[:1].lower()}{random_digits}"
      if netid not in generated_netids:
        generated_netids.add(netid)
        break
    
    val.append((netid, full_name, 200, 40))
    
    mycursor.executemany(query, val)
```
We begin by selecting a random first name and last name from the JSON files and concatenating them to form a full name. Next, a unique netid is generated using the first two letters of the first name, the first letter of the last name, and a random five-digit number (between 10000 and 99999). This netid is checked if an existing set to ensure it is unique. If the generated netid already exists, the process repeats until a unique netid is created. Once validated, the netid, full name, and initial data values are added to a batch for insertion. Finally, all changes are committed to the database in a single transaction. This script efficiently creates a large dataset, ensuring the database is well-populated and capable of extensively testing for safe and optimized data operations.

# Transaction System
The Transaction System enables users to exchange resources (points or flex passes). This is implemented with a SQL schema design, API endpoints, and validation checks.

## SQL Schema
```sql
CREATE TABLE IF NOT EXISTS requests (
    id INT NOT NULL AUTO_INCREMENT,
    requester_id INT NOT NULL, -- User who created the request
    recipient_id INT NOT NULL, -- User for whom the request is intended
    transaction_type ENUM('donate', 'request') NOT NULL,
    request_type ENUM('flex_pass', 'points') NOT NULL,
    amount INT NOT NULL CHECK (amount > 0),
    status ENUM('pending', 'accepted', 'denied') DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    FOREIGN KEY (requester_id) REFERENCES students(peoplesoft),
    FOREIGN KEY (recipient_id) REFERENCES students(peoplesoft)
);
```

## Structure
- **id:** Auto-incremented primary key for uniquely identifying each transaction.
- **requester_id and recipient_id:** Represent the users involved in the transaction. These are linked to the students table using foreign keys to maintain data consistency.
- **transaction_type and request_type**: 
    - **transaction_type** specifies whether the transaction is a "donation" or a "request."
    - **request_type** distinguishes between "flex_pass" and "points."
    - Both columns use enums to enforce strict value constraints. 
- **amount:** Specifies the quantity of resources being transferred. A CHECK constraint ensures that only positive amounts are valid.
- **status:** Tracks the transaction's progress (pending, accepted, denied). 
- **created_at:** Automatically records when the transaction was created, useful for auditing and analytics.

## API Calls

```javascript
export async function createTransaction(requesterId, recipientId, transactionType, requestType, amount) {
    // Check if the requester exists
    const [requesterRows] = await dining_hall.query(
        `SELECT * FROM students WHERE peoplesoft = ?`,
        [requesterId]
    );
    if (requesterRows.length === 0) {
        throw new Error("Requester not found");
    }

    const requester = requesterRows[0];

    // Verify if the requester has sufficient funds
    if (requestType === 'points' && requester.points < amount) {
        throw new Error("Requester has insufficient points");
    }
    if (requestType === 'flex_pass' && requester.flex_passes < amount) {
        throw new Error("Requester has insufficient flex passes");
    }

    // Check if the recipient exists
    const [recipientRows] = await dining_hall.query(
        `SELECT * FROM students WHERE peoplesoft = ?`,
        [recipientId]
    );
    if (recipientRows.length === 0) {
        throw new Error("Recipient not found");
    }

    // Create a new request
    const [result] = await dining_hall.query(
        `INSERT INTO requests (requester_id, recipient_id, transaction_type, request_type, amount) VALUES (?, ?, ?, ?, ?)`,
        [requesterId, recipientId, transactionType, requestType, amount]
    );
    return { requestId: result.insertId, status: "pending" };
}
```

- Validates the existence of both requester and recipient.
- Checks if the requester has sufficient resources (points or flex_passes).
- Inserts a new transaction into the requests table and returns the ID for tracking.
```javascript
export async function acceptTransaction(requestId) {
    // Get request details
    const [requestRows] = await dining_hall.query(
        `SELECT * FROM requests WHERE id = ? AND status = 'pending'`,
        [requestId]
    );

    if (requestRows.length === 0) {
        throw new Error("Request not found or already processed.");
    }

    const { requester_id, recipient_id, transaction_type, request_type, amount } = requestRows[0];

    // Verify users
    const [requesterRows] = await dining_hall.query(`SELECT * FROM students WHERE peoplesoft = ?`, [requester_id]);
    const [recipientRows] = await dining_hall.query(`SELECT * FROM students WHERE peoplesoft = ?`, [recipient_id]);

    if (requesterRows.length === 0) {
        throw new Error("Requester not found");
    }
    if (recipientRows.length === 0) {
        throw new Error("Recipient not found");
    }

    const requester = requesterRows[0];
    const recipient = recipientRows[0];

    if (transaction_type === 'donate') {
        // For donations: deduct from requester, add to recipient
        if (request_type === 'points') {
            if (requester.points < amount) throw new Error("Requester has insufficient points");
            await dining_hall.query(`UPDATE students SET points = points - ? WHERE peoplesoft = ?`, [amount, requester_id]);
            await dining_hall.query(`UPDATE students SET points = points + ? WHERE peoplesoft = ?`, [amount, recipient_id]);
        } else if (request_type === 'flex_pass') {
            if (requester.flex_passes < amount) throw new Error("Requester has insufficient flex passes");
            await dining_hall.query(`UPDATE students SET flex_passes = flex_passes - ? WHERE peoplesoft = ?`, [amount, requester_id]);
            await dining_hall.query(`UPDATE students SET flex_passes = flex_passes + ? WHERE peoplesoft = ?`, [amount, recipient_id]);
        }
    } else if (transaction_type === 'request') {
        // For requests: deduct from recipient, add to requester
        if (request_type === 'points') {
            if (recipient.points < amount) throw new Error("Recipient has insufficient points");
            await dining_hall.query(`UPDATE students SET points = points - ? WHERE peoplesoft = ?`, [amount, recipient_id]);
            await dining_hall.query(`UPDATE students SET points = points + ? WHERE peoplesoft = ?`, [amount, requester_id]);
        } else if (request_type === 'flex_pass') {
            if (recipient.flex_passes < amount) throw new Error("Recipient has insufficient flex passes");
            await dining_hall.query(`UPDATE students SET flex_passes = flex_passes - ? WHERE peoplesoft = ?`, [amount, recipient_id]);
            await dining_hall.query(`UPDATE students SET flex_passes = flex_passes + ? WHERE peoplesoft = ?`, [amount, requester_id]);
        }
    } else {
        throw new Error("Invalid transaction type");
    }

    // Mark the request as accepted
    await dining_hall.query(`UPDATE requests SET status = 'accepted' WHERE id = ?`, [requestId]);

    return { requestId, status: "accepted" };
}
```
- Retrieves transaction details and validates the status (pending).
- Performs the required updates to the database based on transaction type (donate or request).
- Updates the status of the transaction to accepted.

## API Workflow
The API facilitates creating and accepting transactions, ensuring secure and efficient operations.

**Creating a Transaction**

The createTransaction function handles user-initiated requests to exchange resources. Key steps include:

1. Validation:
    - Verifies that the requester and recipient exist in the student's table.
    - Checks that the requester has sufficient resources (points or flex passes) for the transaction.
2. Insertion:
    - If validation passes, the transaction details are inserted into the requests table with a default status of "pending."
3. Response:
    - The server returns the newly created transaction's ID and status, allowing the client to track its progress.

**Accepting a Transaction**

The **acceptTransaction** function processes pending transactions when they are approved. Key steps include:

1. Validation:
    - Confirms the transaction exists and is still pending.
    - Ensures the requester and recipient are valid users.

2. Resource Updates:
    - Depending on the transaction type:
        - For donations: Resources are deducted from the requester and added to the recipient.
        - For requests: Resources are deducted from the recipient and added to the requester.
    - Resource updates are performed using SQL queries, ensuring atomic operations for data consistency.

3. Status Update:
    - Marks the transaction as "accepted," preventing further modifications.


## Example of Transaction

### Creating a Transaction
To create a transaction, the client sends a POST request with a JSON payload to the API endpoint.
Request:

**Endpoint:** POST /api/transactions

**Payload:**
```json
{
  "requesterId": 101,
  "recipientId": 202,
  "transactionType": "donate",
  "requestType": "points",
  "amount": 50
}
```

**Response:** If the transaction is created successfully, the server returns:
```json
{
  "requestId": 1,
  "status": "pending"
}
```

### Accepting a Transaction
To accept a pending transaction, the client sends a PUT request with the transaction requestId.
Request:

**Endpoint:** PUT /api/transactions/accept

**Payload:**
```json
{
  "requestId": 1
}
```
**Response:** If the transaction is accepted successfully, the server returns:
```json
{
  "requestId": 1,
  "status": "accepted"
}
```

### To-do/enhancements
- Record to the ledger to keep track of all transactions and remove processed transactions to improve performance.
- Only allow logged-in users using JWT to create and accept transactions matching the requester ID

## Reviews

The **Reviews Table** is a fundamental component of the dining hall feedback system. Its purpose is to store, manage, and organize reviews provided by users (e.g., students, staff) about their experiences at dining halls. This table enables the collection of structured feedback that can be used to enhance services, address concerns, and guide decision-making processes.

---

### **Structure**
The Reviews Table is designed with the following key columns:

1. **`id`**: Uniquely identifies each review in the table. This ensures every review has a distinct and retrievable record.

2. **`diningHall`**: Stores the name of the dining hall being reviewed (e.g., "North Dining Hall").This allows users and administrators to associate feedback with specific dining locations.

3. **`reviewText`**: Captures detailed comments from users about their experience. This might include observations about:
     - Food quality (e.g., freshness, taste, variety).
     - Cleanliness and ambiance of the dining hall.
     - Friendliness and efficiency of the staff.
   

4. **`rating`**: Quantifies user satisfaction with the dining hall.
     - **1**: Very dissatisfied.
     - **5**: Extremely satisfied.
   - Why It's Important: Simplifies comparisons and enables statistical analysis, such as calculating average ratings or tracking trends over time.

5. **`reviewerName`**: Stores the name of the person submitting the review, if provided. Can help personalize feedback or verify submissions (e.g., identifying frequent reviewers).

6. **`reviewDate`**: Records when the review was created and allows for chronological sorting of reviews and tracking changes over time.


#### **SQL Schema**


```sql
CREATE TABLE IF NOT EXISTS reviews (
    id INT AUTO_INCREMENT PRIMARY KEY,                  -- Unique review ID
    diningHall VARCHAR(100) NOT NULL,                   -- Name of the dining hall
    reviewText TEXT NOT NULL,                           -- Detailed review text
    rating TINYINT CHECK (rating >= 1 AND rating <= 5), -- Rating between 1 and 5
    reviewerName VARCHAR(100),                          -- Optional reviewer name
    reviewDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP      -- Timestamp of the review
);
```



---

### **Purpose of the Table**
- **Feedback Collection**: This table is central to gathering structured user feedback on dining services.
- **Performance Tracking**: Helps administrators track dining hall performance over time by analyzing trends in ratings and comments.
- **User Engagement**: Provides users with a platform to express their opinions, which can lead to increased satisfaction and trust.
- **Decision Support**: Qualitative and quantitative data from reviews can guide improvements, such as menu adjustments, facility upgrades, or staff training.

---

### **Example Use Cases**
1. **Improvement Identification**:
   - Reviews indicate consistent complaints about the variety of vegetarian options in "South Dining Hall."
   - Administrators use this feedback to introduce new vegetarian meals.

2. **Highlighting Strengths**:
   - "East Dining Hall" consistently receives high ratings (4.5–5) for cleanliness.
   - Management uses this data for marketing purposes to attract more users.

3. **User Insights**:
   - Students planning their meals can view aggregated ratings and comments to decide which dining hall to visit for a specific meal type.

---

### API Example for Reviews

#### 1. Submit a Review
- **Endpoint**: `POST /reviews`
- **Request Body**:
    ```json
    {
        "diningHall": "South Dining Hall",
        "reviewText": "The food was fresh, but the service was slow.",
        "rating": 3,
        "reviewerName": "Alice Johnson"
    }
    ```
- **Backend Logic**:
    - Validate that the `rating` is between 1 and 5.
    - Ensure `diningHall` and `reviewText` are not empty.
    - Store the review in the `reviews` table.

---

#### 2. Fetch All Reviews
- **Endpoint**: `GET /reviews`
- **Sample Response**:
    ```json
    [
        {
            "id": 1,
            "diningHall": "North Dining Hall",
            "reviewText": "The food was amazing! I loved the pasta station.",
            "rating": 5,
            "reviewerName": "John Doe",
            "reviewDate": "2024-12-01T12:30:00Z"
        },
        {
            "id": 2,
            "diningHall": "East Dining Hall",
            "reviewText": "Great service, but the food could be warmer.",
            "rating": 4,
            "reviewerName": "Jane Smith",
            "reviewDate": "2024-12-01T13:00:00Z"
        }
    ]
    ```

---

### Key Benefits
1. **Actionable Data**: Insights from reviews help dining hall administrators make data-driven decisions.
2. **User Satisfaction**: Providing a platform for reviews empowers users and improves their overall dining experience.
3. **Transparency**: Sharing feedback promotes transparency and builds trust among users.

---

### Future Enhancements
- Add fields for photo uploads (e.g., users can attach photos of meals).
- Allow users to "like" or "dislike" specific reviews for better community interaction.

## JWT authentication

## Significance

This project demonstrates best practices in:

1. Scalability:
    - Fake data generation ensures the app performs well under heavy loads.
    - Efficient database queries minimize latency.

2. Robustness:
    - Comprehensive validation checks prevent unauthorized or invalid transactions.
    - The use of enums and constraints enforces strict data integrity.

3. User Experience:
    - The clear separation of concerns (e.g., creating vs. accepting transactions) simplifies the user interface.
    - Real-time status updates improve transparency and trust.

4. Extensibility:
    - The system can be extended to support additional transaction types or new resources.
    - Modular API design facilitates future enhancements.