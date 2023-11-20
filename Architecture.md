The architecture  involves a typical client-server model with a RESTful API. 
![image](https://github.com/Deainsi/fortecya_lviv/assets/80642336/86e7291a-28f2-446a-aaaa-b1be8f673ece)

### Frontend (React)
**Description**: The user interface is developed using React, providing an interactive and responsive user experience.

**Responsibilities**:
- Renders the user interface for inputting apartment links and displaying the comparison results.
- Communicates with the backend API to send and receive data.
- Provides an intuitive and user-friendly environment for users to interact with the comparison service.

### Backend (Python FastAPI)
**Description**: The backend, powered by FastAPI, manages data processing, web scraping, and interaction with the database.

**Responsibilities**:
- Implements the RESTful API endpoints to handle requests from the frontend.
- Conducts web scraping to gather apartment data from the provided URLs.
- Performs the comparison analysis between the apartments.
- Manages interaction with the PostgreSQL database to store temporary data during the comparison process.

### Database (PostgreSQL)
**Description**: PostgreSQL serves as the data storage system for temporary data during the comparison process.

**Responsibilities**:
- Stores temporarily scraped data for comparison purposes.
- Provides a structured storage solution for the information gathered from apartment links.
- Supports the backend in managing and retrieving data for the comparison process.

### Communication Flow
1. **User Interaction:**
Users interact with the React frontend, entering the URLs of apartments they want to compare.
The frontend sends this information to the backend through RESTful API calls.
2. **Backend Processing:**
FastAPI receives the URLs and initiates the web scraping process to collect apartment data from the links.
The scraped data is temporarily stored in the PostgreSQL database.
3. **Comparison Analysis:**
The backend conducts the comparison analysis based on the data retrieved.
The comparison results are generated and temporarily stored in the database.
4. **Data Retrieval:**
The React frontend requests the comparison results from the backend using API calls.
5. **Presentation to User:**
The frontend renders the comparison results obtained from the backend and displays it to the user.



