	Docker : What is it? - Docker is a computer program that performs operating-system-level virtualization also known as containerization
	- Docker and Testing is a great Pairing
	- With Docker it's easy to create Consistent and Reproduceable Isolated test environments
	
	- Continuous Integration and Testing (automated) go hand in hand
	- Need to have adequate test coverage. Relying on CI/CD without adequate test coverage is not a great idea

	- We can use Docker for Parallel Testing (reduce the time it takes to run your test suite)
	- Think of Containers as light weight processes instead of Mini VMs
	- Multiple light weight processes running simultaneously can simulate Parallel Testing behaviour

	- Unlike VMs which include a full guest OS and can be many MB in size, Docker Containers share a common OS kernel and are very lightweight. 
	- This Lightweight property makes Docker Containers very easy to move around and quick to start, run, and scale.
	- Containers pack a lot more applications or versions of an application per server than VMs, so they're ideal for load and performance testing. New Docker containers can be spun up in the cloud in seconds and are great for testing an application against real-world user behaviour.

	- For QA, Docker solves the classic problem of ensuring that you test the same application that has been deployed.
	- Because everything the application needs to run is packaged in the container, it can run predictably and consistently across the deployment pipeline

Docker workshop - https://bolcom.github.io/docker-for-testers/

After finishing the workshop you will know how to:

	1. Start and stop containers
	2. Build your own images
	3. Run your own test database with test data
	4. Run your own Selenium Grid for web testing

