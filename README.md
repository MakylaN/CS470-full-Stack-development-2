# CS470-full-Stack-development-2
CS 470 Project Two
Conference Presentation: Cloud Development
Complete Presentation Script — Narrative Version
Prepared from the uploaded CS 470 Project Two presentation. The script follows the presentation
slide-by-slide and preserves the terminology and narrative provided in the source.
Slide 1
Hi there, I'm Makyla Nixon. I am a senior at Southern New Hampshire University, where I am pursuing a
bachelor's degree in computer science. I'm happy and inspired to give you the information you need to learn
about cloud programming.
Slide 2
The purpose of this presentation is to share what I learned while moving from a traditional full-stack
application to a cloud-based application using AWS microservices. I want to explain the process in a way
that makes sense to both technical and nontechnical audiences. Instead of focusing only on the technical
terms, I'll explain what I did, some of the challenges I ran into, and how using the cloud changed the way the
application was built and managed. Throughout this project, I worked with technologies such as Angular,
Node.js, Docker, MongoDB, Amazon S3, Lambda, API Gateway, DynamoDB, and IAM. The biggest thing I
learned is that moving an application to the cloud is not just about putting the application on an AWS server.
It involves changing how the application is built, deployed, secured, and scaled.
Slide 3
I started with a more traditional full-stack architecture where the frontend, backend, and database were
closely connected. The application used Angular for the frontend, Node and LoopBack for the API, and
MongoDB for data storage. As I migrated the application, I started separating those responsibilities into
cloud services. The frontend could be hosted using Amazon S3, the API could be handled through API
Gateway and Lambda, and the database could move toward DynamoDB. This approach makes each part
of the application more independent. Instead of one large application doing everything, individual services
can perform specific jobs.
Slide 4
One of the first steps in my cloud development experience was containerization. Docker allowed me to
package different parts of the application into separate containers. For example, the frontend, backend API,
and MongoDB database could each run in their own environment. Docker Compose was especially useful
because it allowed me to manage multiple containers together. Instead of starting every service individually,
Compose allowed me to define how the services worked together, including networking and dependencies.
I did run into issues with older versions of Angular, Node, and npm during this process. That experience
showed me how important version compatibility is when working with containers and older applications.
Overall, Docker Compose made the development environment much more consistent and easier to
reproduce.
Slide 5
Serverless was one of the biggest changes in how I thought about cloud development. Serverless does not
mean there are no servers. It means the developer does not have to manage the underlying servers. AWS
handles much of the infrastructure, including scaling and availability. Amazon S3 is an example of a service
that can be used in a serverless architecture. S3 provides object storage, meaning files are stored as
objects inside buckets. Compared with local storage, S3 is designed to be accessed over the network and
can scale much further than the storage on a personal computer. For my application, S3 provided a way to
host the Angular frontend without having to maintain a traditional web server.
Slide 6
The next step was connecting the frontend to a serverless backend. API Gateway acts as the entry point for
API requests. Instead of the Angular application directly communicating with a traditional server, requests
can be sent to an API Gateway endpoint. API Gateway then invokes a Lambda function. Lambda allows the
application logic to run as individual functions instead of requiring an entire server to stay running. The basic
flow is Angular sending a request to API Gateway, API Gateway invoking Lambda, and Lambda performing
the required operation against the database. The scripts involved include the Lambda function code, API
configuration, frontend service calls, and deployment configuration. This separation makes the application
more flexible because each piece can be developed and scaled independently.
Slide 7
MongoDB and DynamoDB are both NoSQL databases, but their data models are different. MongoDB stores
information as documents inside collections. The documents are flexible, which makes MongoDB useful
when the structure of the data may change. During my project, I worked with MongoDB for the application
data and used queries to retrieve documents and search for specific information. DynamoDB uses tables
containing items and attributes. Instead of designing the database mainly around flexible queries,
DynamoDB is designed around the specific ways the application needs to access its data. The partition key
is especially important because it determines how DynamoDB stores and retrieves information efficiently.
The queries and operations are also different. With MongoDB, I could use commands such as find and
findOne to search documents. With DynamoDB, common operations include GetItem, Post, PutItem,
UpdateItem, and DeleteItem. The scripts needed include the database configuration, query or
database-operation code, Lambda functions, and IAM permissions. The Lambda functions can perform the
DynamoDB operations and return the results to the API. The biggest thing I learned is that switching from
MongoDB to DynamoDB is not just changing the database connection. The application's data model and
queries need to be designed around how the data will actually be used.
Slide 8
Elasticity allows cloud resources to scale with demand. The pay-for-use model means many services
charge according to actual usage rather than requiring fixed infrastructure to remain running.
Slide 9
For example, my Lambda function uses an IAM role that gives it permission to access the resources it
needs, such as DynamoDB or S3. This helps keep the application secure because the Lambda function
only gets the permissions it needs instead of having access to everything. The main idea was to follow the
principle of least privilege, giving the application only the permissions it actually needs. This makes the
application more secure and helps prevent unauthorized access to other AWS resources. The custom
policies I created were focused on giving my application the permissions it needed to access the database,
storage, and logging services. I followed the principle of least privilege, meaning I only gave the application
the permissions it needed to perform its job. This helped make the application more secure and reduced the
chance of unauthorized access.
Slide 10
There are three main points I would take away from this experience. First, cloud migration is more than
moving an application from one computer to another. The architecture itself can change as services
become separated and managed independently. Second, serverless development can reduce the amount
of infrastructure that developers have to manage. Services like S3, API Gateway, and Lambda allow
developers to focus more on the application and less on maintaining servers. Finally, security needs to be
part of the architecture from the beginning. IAM roles, policies, least privilege, and controlled access are
critical when applications are made up of multiple cloud services. Overall, this project helped me understand
that cloud development is really about designing an application to be scalable, flexible, secure, and easier
to maintain. Thank you for your time.
Presentation:
https://youtu.be/sjYMA-Y4lYk
