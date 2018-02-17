### For Dashboard View

1. Create a service for getting the most executed actions/commands (should be a HttpMethod GET, since no data is sent on the request)
2. Create a service for getting last actions/commands executed (should be a HttpMethod GET, since no data is sent on the request)
3. Center the canvas whenever user has selected less than 3 data stream to visualize

### For Security View

3. Create a service for key creation, taking into account all the permissions associated. (should be a HttpMethod POST, since it is a security action)

### For Actions/Commands View

4. Create a service for adding new actions/commands (should be a HttpMethod POST, since many data will be going to the server)
5. Create a service for updating new actions/commands already implemented (should be a HttpMethod PATCH, since we will be updating part of the data)


### Global Scope
6. Define Error Handling on Middleware-api
7. Define what-if scenarios and best approach to tackle them
8. Analyze integration with Zookeeper & Docker
9. Analyze how the IPs will be resolved for the services and UI
10. Create different files to reflect responsabilities isolation (i.e JavaScript, HTML, CSS, etc.)
11. Analyze CORs problem, best approach to solve it and contrast it with solution already implemented
12. VUE