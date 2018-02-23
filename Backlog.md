## For Dashboard View
### From middleware-api perspective
1. Create a service for getting the most executed actions/commands (should be a HttpMethod GET, since no data is sent on the request)
2. Create a service for getting last actions/commands executed (should be a HttpMethod GET, since no data is sent on the request)
3. Implement Junit for the Controller
### From ui perspective
4. Center the canvas whenever user has selected less than 3 data stream to visualize
5. Define a better way to get a random color from main color family (for charts)
6. Let hamburguer menu to disappear when clicking/touching anywere
7. Avoid moving right the main title when displaying the hamburguer menu
8. Align down actions & commands charts

### For Security View
### From middleware-api perspective
9. Create a service for key creation, taking into account all the permissions associated. (should be a HttpMethod POST, since it is a security action)

### For Actions/Commands View
### From middleware-api perspective
10. Create a service for adding new actions/commands (should be a HttpMethod POST, since many data will be going to the server)
11. Create a service for updating new actions/commands already implemented (should be a HttpMethod PATCH, since we will be updating part of the data)


### Global Scope
12. Define Error Handling on Middleware-api
13. Define what-if scenarios and best approach to tackle them
14. Analyze integration with Zookeeper & Docker
15. Analyze how the IPs will be resolved for the services and UI
16. _Create different files to reflect responsabilities isolation (i.e JavaScript, HTML, CSS, etc.)  ==> DONE!_
17. Analyze CORs problem, best approach to solve it and contrast it with solution already implemented
18. VUE
19. Analyze possibility to include some persistence on front-end side (to improve ux and reflect preferences)