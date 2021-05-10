<p align="center"><img src="https://user-images.githubusercontent.com/26766163/117576734-e7049e80-b0de-11eb-9817-e735f94734d6.png"
alt="Repota Logo" width="200" height="200"/>
</p>

# Repota
Repota is designed to be a service report application for automobile technicians for auto dealerships and rental companies. With Repota, technicians are free to create, review, edit and delete their reports for services they have performed on automobiles with the option to export them to PDFs.

***
# Development Environment 
<h3><u>Frameworks and Languages</u></h3>

* Repota App
    * [Angular - 11.0.4](https://angular.io/guide/setup-local)
    * [Ionic - 6.12.0](https://ionicframework.com/docs/v1/guide/installation.html)
* Horton Backend
    * [Golang - 1.15.3](https://golang.org/dl/)
* OpenAPI
    * [Swagger Editor](https://editor.swagger.io/)
* Database
    * [MySQL - 8.0](https://dev.mysql.com/downloads/shell/)

<h3><u>Tools</u></h3>

* OS Name: 
   * [Microsoft Windows 10](https://g.co/kgs/bno4hd)
* JetBrains:
   * [WebStorm IDE - 2020.3](https://www.jetbrains.com/webstorm/download/) 
   * [GoLand IDE - 2020.3](https://www.jetbrains.com/go/download/)
   * [DataGrip IDE - 2020.3](https://www.jetbrains.com/datagrip/download/)
* Postman
  * [Postman](https://www.postman.com/)
* Docker
  * [Docker Desktop](https://www.docker.com/get-started)

***

# Run the Project `Locally`

* All changes (besides MySQL details, the database, and 3rd Party API config files) have been made for anyone to run locally.

<h3><u>Requirements</u></h3>

* [Git](https://git-scm.com/downloads)
* [NPM](https://www.npmjs.com/get-npm)
* [Golang - 1.15.3](https://golang.org/dl/)
* [MySQL](https://dev.mysql.com/downloads/shell/)

<h3><u>Clone the Project</u></h3>

#### Open a directory of your choice in Command-Line and enter:
```cmd
$ git clone https://github.com/johnshields/Repota-App.git
 ```
***

<h3><u>Repota App</u></h3>

### Open the repository directory in Command-Line and enter:
```bash
$ cd repota/repotaApp
$ npm install @angular/cli
$ npm install
$ npm run build
$ ionic serve 
```
* Localhost: http://localhost:8100
***

<h3><u>Horton Back-end</u></h3>

Ensure you have done the following:

* Create the [Database](https://github.com/johnshields/Repota-App/blob/main/database/REPOTA_DB.sql) in a MySQL Console.
* Edit the [db_config.ini](https://github.com/johnshields/Repota-App/blob/main/horton/go/config/db_config.ini) file with your MySQL details.
* Acquire an App ID and API key from [Back4App](https://www.back4app.com/database/back4app/car-make-model-dataset) to use their service. (First 10k requests are free).
* Add in your App ID and API key into the [back4app config file](https://github.com/johnshields/Repota-App/tree/main/horton/go/config/back4app_config.ini).

### Open the repository directory in Command-Line and enter:
```bash
$ cd horton
$ go mod download
$ go build && go run main.go
```
* http://localhost:8080/api/v1
***

###### END OF HOME