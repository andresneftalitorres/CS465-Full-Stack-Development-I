# CS465-Full-Stack-Development-I

### Architecture

In this comprehensive full-stack project, I employed various frontend development methodologies. One approach involved utilizing Express with HTML templates and JavaScript. This approach facilitated server-rendered pages, wherein the server transmits fully rendered HTML to the client on each request. This method was suitable for smaller, less interactive pages due to its simplicity.
Conversely, I also utilized a single-page application (SPA) powered by Angular. The Angular SPA rendered views on the client side, providing a dynamic user experience. It updated content without necessitating full-page reloads to enhance responsiveness. While Express managed page routing on the server, Angular handled routing on the client. This resulted in smoother transitions and a more interactive user experience.
The backend utilized a NoSQL MongoDB database. MongoDB offers flexibility in managing unstructured data, which is advantageous in full-stack development where requirements evolve. MongoDB’s document-based structure aligns well with JSON, facilitating seamless data transfer between the frontend and backend.

### Functionality

JSON (JavaScript Object Notation) is a lightweight data format that resembles JavaScript objects. While JavaScript is a programming language for adding dynamic behavior to web pages, JSON is utilized to structure and transmit data between the frontend and backend. In my project, JSON responses from the Express API were received by the Angular SPA, enabling seamless data exchange and updates. Throughout the full-stack development process, I revised code to optimize efficiency.

### Testing

In a full-stack application, methods correspond to HTTP verbs such as GET, POST, PUT, and DELETE, which are employed for CRUD operations. These verbs are managed by endpoints, which are the API routes that execute these operations. Security layers, such as JWT authentication, introduce complexity during testing because valid tokens are necessary for testing protected routes.
To validate API endpoints, I employed tools such as Postman for manual testing of requests and ensuring the correctness of responses. Additionally, I utilized automated tests in Angular to verify the proper interaction of UI components with the backend. Testing with authentication involved generating and incorporating tokens into requests to simulate authenticated user flows. This approach provided insights into how authorization influences data retrieval and validation in practical applications.

### Reflection

This course has significantly advanced my professional objectives by enhancing my comprehension of full-stack development workflows. I have gained knowledge in designing backend APIs, constructing responsive frontend applications, and connecting NoSQL databases with Express. Furthermore, I have developed skills in effectively building RESTful APIs, constructing Single Page Applications (SPAs) with Angular, structuring projects for maintainability, utilizing JSON for frontend-backend integration, and performing API testing with security considerations.
These skills enhance my marketability in the software development field. I can now confidently contribute to projects that require a comprehensive understanding of how frontend and backend systems communicate, testing and securing applications, and constructing scalable, reusable user interface components.
