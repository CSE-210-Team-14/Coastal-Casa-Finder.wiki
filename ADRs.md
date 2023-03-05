
***
Issue: Describe the architectural design issue you’re addressing, leaving no questions about why you’re addressing this issue now. Following a minimalist approach, address and document only the issues that need addressing at various points in the life cycle.

Decision: Clearly state the architecture’s direction—that is, the position you’ve selected.

Status: The decision’s status, such as pending, decided, or approved.

***

Issue: Deciding a database to store the landlord's user information. We were conflicted in choosing between MySQL, Oracle, Postgres, MongoDB

Decision: We ended with MySQL for the following reasons.
* Open-source: MySQL is free and open-source software, which means it can be used and modified without licensing fees.

* Wide platform support: MySQL can run on various operating systems, including Windows, Linux, and macOS.

***
Issue:
We have several options available, including Spring Boot, Node.js, Django, and Ruby on Rails.

Decision:
After evaluating our options, we have decided to use Spring Boot for our application development.

Reasoning:
There were several factors that led us to choose Spring Boot:

Robustness: Spring Boot is a popular and well-established framework with a large community of developers actively contributing to its development. It has a proven track record of being robust, reliable, and scalable, making it an ideal choice for building enterprise-level applications.

Spring Ecosystem: Spring Boot is built on top of the Spring framework, which provides a rich ecosystem of modules and tools for building Java applications. This allows developers to easily integrate with other Spring-based applications and libraries, making it a flexible and versatile choice for development.

Rapid Application Development: Spring Boot provides many features out of the box, such as embedded servers and pre-configured templates, which enable developers to quickly set up and deploy applications. This can significantly speed up the development process and reduce time-to-market.

Community Support: Spring Boot has a large and active community of developers who contribute to its development, offer support, and share knowledge. This provides an opportunity for our team to leverage the community's expertise and collaborate with other developers to solve problems and improve our application.

Integration: Spring Boot can integrate with a wide range of technologies and platforms, including databases, messaging systems, cloud services, and more. This makes it a versatile choice for development, and allows us to easily integrate our application with other systems.

* High performance: MySQL is known for its high performance and scalability, making it suitable for large-scale applications.

* Easy to use: MySQL is easy to install and manage, with a straightforward setup process.

* Integration with other software: MySQL is widely used and supported, which means that it can easily integrate with other software and tools, such as programming languages, frameworks, and content management systems (CMS).

***
Issue:
We have several options available, including session-based authentication, token-based authentication, and JWT tokens.

Decision:
After evaluating our options, we have decided to use JWT tokens for authentication.

Reasoning:
There were several factors that led us to choose JWT tokens:

Stateless Authentication: JWT tokens provide a stateless mechanism for authentication. This means that the server does not need to maintain session information for each user, which can improve scalability and performance.

Security: JWT tokens are digitally signed and can be encrypted, making them a secure mechanism for authentication. They can also be used to enforce access control and implement other security features.

Flexibility: JWT tokens can be used across different domains and platforms, making them a flexible choice for authentication. They can also be used for other purposes, such as exchanging information between different applications.

Industry Standard: JWT tokens are widely used in the industry and have become a de-facto standard for token-based authentication. This means that there is a lot of documentation, libraries, and community support available for developers.

Decoupled Architecture: JWT tokens allow for a decoupled architecture, where the authentication service is separate from the application service. This can make it easier to scale and maintain the application, as well as provide a more modular and flexible architecture.

***


