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
Currently in this project we are using MySQL to store user data, reviews of dining halls, and JWT authentication. These consits of seperate databases containing the neccesary tables and schemas. 

## User Data
User data consists of First Name, Last Name, PeopleSoft (their id), NetID (unique login username), Flex Passes, and Points. Flex passes and points are a form of currency that can be used to purchase food. Flex passes can be used to give access to dining halls for people without a Meal Plan and small meal bundles at Cafes and Fast Food. Points is an alternative currency which cane be used at cafes and certain retail stores. 

### Fake Data
We first needed to have a large amount of fake data of students to be able to test the functionality of the Web App. We used a simple script coded in python to generate this data using a json of first and last names found at https://github.com/dominictarr/random-name/tree/master. 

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
We first get a random first name and last name from the jsons and concatenate them. Then we generate a random netid using the first 2 letters of the first name and first letter of the last name for the string part. We then generate a random number form 1000 to 9999, concatenate and check if it exists within the set. If so, generate a new number. If not, break the loop and append the netid.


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