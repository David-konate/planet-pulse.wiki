# Getting Started
  
## Installation
 
You must clone the repository 
 
```bash
#work with a SSH key otherwise go with the HTTPS.
git clone git@github.com:David-konate/planet-pulse.git 

#verify si the project is here
ls

#go to the project front
cd planet-pulse-front

#open the project with VSC
code .

#go to the project back
cd planet-pulse-back

#open the project with Intellij
idea64.exe .

#launch back Spring with Maven
./mvnw spring-boot:run

#launch front with live server
click on the button on the Visual Studio Code at the right bottom or right click on the page you want to open then click on live server

```

## Environment variables

| Variable | Purpose | Where to get it |
|----------|---------|-----------------|
| API_KEY | Token API to get the countries | [[API COUNTRIES](https://restcountries.com/apis/countries)] |
| API_URL | API URL used to access to the external service | [[API COUNTRIES](https://restcountries.com/)] |
| DB_USER | user connexion for the localhost and for the deployment | You must know it from your psql ! |
| DB_PASSWORD | password connexion for the localhost and for the deployment | You must know it from your psql ! |
| DB_NAME | name of your database | It's planet_pulse |
| DB_PORT | Your number port | You must know it from your machine! |
| DB_URL | DB host or full connection URL | You must know it from your psql! |
 
<!----- ## Common problems
 
> TODO: What blocked you during your own setup? That is exactly what belongs here. ------>
 
