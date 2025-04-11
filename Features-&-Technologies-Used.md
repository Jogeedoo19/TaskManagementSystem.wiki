
## **🚀 Features**

Here’s what the system either includes or is expected to support based on common design patterns and project files:

1. ### 📝 Task Creation
   - Users can create tasks by specifying:
     - Title
     - Description
     - Due Date
     - Priority Level (e.g., Low, Medium, High)
     - Tags (optional)

2. ### ⚙️ Task Management
   - Assign tasks to individual users or teams.
   - Set and modify task status (e.g., New, In Progress, Completed, Blocked).
   - Edit task metadata such as due date, title, and description.
   - Archive completed or outdated tasks for future reference.

3. ### 📈 Task Tracking
   - View task progress through dashboards or Gantt-like charts (optional).
   - Sort and filter tasks by user, priority, or due date.
   - Receive deadline reminders and overdue notifications.

4. ### 👥 User Authentication & Roles
   - Secure access using login credentials.
   - Role-based access control (Admin, Manager, User).
   - Different levels of permissions for task creation, updates, and deletions.

5. ### 🔔 Notifications (Optional/Future Scope)
   - Email or in-app notifications for task updates or assignments.
   - Integration with tools like Slack, Jira, or email.

---

## **🛠 Technology Stack**

- **Programming Language:** Java 17+ (assumed)
- **Framework:** Spring Boot (for web and RESTful APIs)
- **Database:** MySQL or PostgreSQL (check `application.properties`)
- **Frontend:** Thymeleaf, JSP, or React (depending on future implementation)
- **Build Tool:** Maven (`pom.xml` detected)
- **Authentication:** Spring Security (optional)
- **Containerization:** Docker + Docker Compose
- **Testing:** JUnit, Mockito (suggested for backend testing)



