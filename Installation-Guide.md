## **📦 Installation Guide**

Here’s how to set up and run the TaskManagementSystem locally:

1. **Clone the Repository**
   ```bash
   git clone https://github.com/Jogeedoo19/TaskManagementSystem.git
   cd TaskManagementSystem
   ```

2. **Configure the Environment**
   - Set your DB credentials in `src/main/resources/application.properties`.
   - Ensure MySQL or PostgreSQL is installed and running.
   - Create a database (e.g., `task_management_db`) if not auto-created.

3. **Build the Project**
   ```bash
   ./mvnw clean install
   ```

4. **Run the Application**
   - If using Spring Boot:
     ```bash
     ./mvnw spring-boot:run
     ```
   - Or use Docker:
     ```bash
     docker-compose up --build
     ```

5. **Access the System**
   - Open your browser and go to: [http://localhost:8080/](http://localhost:8080)

