### Installation

1. Clone the repo
  ```sh
   git clone https://github.com/martinanajdovska/employee-management.git
```
2. Run the Docker container
   * Create a .env file and set up your environment variables for the database following the .env.example template
   * ```
     docker-compose up
     ```
4. Backend
   * Inside the backend folder
   * Create a .env file and set up your environment variables following the .env.example template
   ```
    ./mvnw spring-boot:run
   ```
5. Frontend
   ```sh
    cd frontend
    npm install
    npm run dev
   ```

# In this team project, I developed key administrative and employee-facing features for the EmployeeOS platform, ensuring smooth integration between the React frontend and Spring Boot backend.

Employee Features
- Built the profile dashboard with tracked working hours and monthly salary calculations.
- Implemented the leave request system for employees.
- Developed the company calendar to display holidays, events, and meetings.

HR & Administrative Features
- Implemented Add/Delete Employee functionality with PostgreSQL data persistence.
- Created the Employee List dashboard with access to salaries and department data.
- Developed the HR leave approval workflow with a calendar for managing requests.
- Built a Survey Dispatch system for sending questionnaires to selected employees.
