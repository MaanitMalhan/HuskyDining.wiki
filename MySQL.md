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



## JWT authentication