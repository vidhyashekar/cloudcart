GitHub CI/CD

Our goal is to automate the process of building, testing, packaging and deploying CloudCart.

CloudCart CI/CD pipeline
1. Developer pushes code to GitHub
   
   Push or create a pull request.
2. CI — Continuous Integration
   - Checkout source code
   - Set up Go
   - Download dependencies
   - Run tests
   - Build Go applications
3. Build Docker images
   
   Build images for Auth, Product, Order and Notification services.
4. Push images to Docker Hub
   
   Publish versioned images to a container registry.
5. CD — Continuous Deployment
   
   Update Kubernetes deployments with the newly published images.
6. Verify deployment
   
   Check rollout status and application health.