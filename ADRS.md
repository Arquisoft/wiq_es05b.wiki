
# ADR 01 - Javascript

## Decision Accepted ✅

Using JavaScript to code the application's frontend and backend

### Pros
- JavaScript is an interpreted lightweight programming language, which significantly reduces the time required for compilation, resulting in faster development cycles.
- JavaScript's simplicity and versatility make it an ideal choice for both frontend and backend development, allowing developers to effortlessly switch between different platforms and frameworks.
- JavaScript's widespread adoption and extensive community support provide developers with a vast array of resources, libraries, and frameworks, empowering them to build robust and scalable applications.
- JavaScript's dynamic nature allows for flexible and agile development, enabling developers to quickly iterate and adapt to changing requirements.

### Cons
- Steep learning curve for team members unfamiliar with JavaScript, requiring additional time and effort for training.
- Limited debugging capabilities, potentially leading to longer troubleshooting and bug-fixing cycles.
- Lack of strong typing and compile-time checks may result in more runtime errors and potential issues.
- JavaScript's dynamic nature can make code maintenance and refactoring more challenging.

### Alternatives

- Using other frontend technologies: This would not be fit for our project since it is possible that compatibility issues may arise due to JavaScript being the predominant frontend technology to date.
- Using other backend technologies: While PHP is still widely used as a backend technology in 2024, leveraging Node.js will undoubtedly reduce costs and development time by minimizing research and documentation tasks for the general-purpose developers within the team.
- Developing a desktop/local app instead of a web-based system: While this approach would eliminate the deployment complexities associated with web apps, a web-based system offers a more consistent user base due to the ease of access and the tools available in each client's web browser.

# ADR 02 - QG Microservice

## Decision Accepted ✅

Creating a new microservice for the question generation service.

### Pros
- The architectural design of the project is significantly improved, leading to better scalability, maintainability, and reusability.
- The new microservice allows for easier integration with other services and systems.
- The separation of concerns enhances the overall modularity and flexibility of the application.

### Cons
- A new service will need to be created, implying additional work for the team.

### Alternatives

- Implementing it in an already existing service: This approach does not align with the project's requirements as there are no suitable alternatives where the new functionality can be seamlessly integrated.

# ADR 03 - Docker

## Decision Accepted ✅

Using Docker to deploy the application.

### Pros
- Docker enables fast and effortless deployment, reducing the time and effort required for setting up the application environment.
- Docker containers require minimal active memory to run, optimizing resource utilization.

### Cons
- Outdated documentation may pose challenges when troubleshooting or seeking guidance.
- Migrating from other virtualization technologies to Docker may involve a learning curve and potential complexities.

### Alternatives

- No alternatives were considered as Docker is regarded as the modern deployment standard for web applications.

# ADR 04 - React

## Decision Accepted ✅

Using React JS to create the user interfaces of the application.

### Pros
- React's component-based architecture allows for granular updates of specific parts of a webpage, resulting in improved performance and user experience.
- React offers unparalleled versatility and extensive customization options, enabling developers to create visually stunning and interactive interfaces.

### Cons
- Mastering React requires understanding complex concepts and advanced patterns, which may require additional learning and practice.
- React has a substantial library and dependency ecosystem, which may increase the initial setup and maintenance overhead.

### Alternatives
- Using JavaScript natively: Opting for native JavaScript development would demand significant effort, time, and expertise, while also compromising the aesthetics and functionality of the frontend.
- Other JavaScript frameworks: Although there are alternative frameworks available, React's large and vibrant community support, coupled with its extensive ecosystem, make it the preferred choice for the project.

# ADR 05 - MongoDB

## Decision Accepted ✅

Using MongoDB as our primary database technology.

### Status
✔️ Accepted

### Pros
- MongoDB offers high speed and availability, ensuring optimal performance and minimal downtime.
- The simple query syntax of MongoDB simplifies database operations and enhances developer productivity.
- MongoDB provides seamless integration and excellent support for JavaScript, aligning well with the project's technology stack.

### Cons
- Adopting a NoSQL database for the first time may require the team to familiarize themselves with new concepts and practices.
- Joining documents in MongoDB can be a more involved and time-consuming task compared to traditional relational databases.

### Alternatives
- Using other types of databases: even though we have more knowledge of relational databases, a document database has a flexible schema, making it a practical solution to online user profiles by storing the attributes that are specific to each user.

# ADR 06 - ExpressJS

## Decision Accepted ✅

Using ExpressJS for the application's backend

### Status
✔️ Accepted

### Pros
- Simple and flexible

### Cons
- It's new for the team so it will need research
- Lacks structure or convention for organizing your code

### Alternatives
- No alternatives were suggested as ExpressJS is one of the most popular framweorks for building web applications and it's simple and quick to link with databases, such as MongoDB.


# ADR 07 - TBD

## Decision Accepted ✅

Changing from Gitflow to Trunk Based Development

### Status
✔️ Accepted

### Pros
- More centralized development.
- Trying new team techniques.

### Cons
- It will take some practice to fully understand how to sync our work properly

### Alternatives
- Gitflow: Too many branches.