<p align="center"><img src="https://i.ibb.co/wBQGdvT/repota-App-logo.png"
alt="Repota Logo" width="200" height="200"/>
</p>

# Repota
Repota is designed for automobile technicians to fill out service reports for auto dealerships and rental companies. 
The reports are done in a step-by-step process. 
Technicians can not only create their reports they can view, edit, delete and export them to a PDF. 
This app is a necessity for technicians for their day-to-day work.

***
# Development Environment 
<h3><u>Frameworks and Languages</u></h3>

* Repota App
    * [Angular - 11.0.4](https://angular.io/guide/setup-local)
    * [Ionic - 6.12.0](https://ionicframework.com/docs/v1/guide/installation.html)
* Horton Backend
    * [Golang - 1.15.3](https://golang.org/dl/)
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
  * [Postman v8.0](https://www.postman.com/)
* Docker
  * [Docker Desktop](https://www.docker.com/get-started)

***

# Run the Project
<h3><u>Requirements</u></h3>

* [Git](https://git-scm.com/downloads)
* [Angular - 11.0.4](https://angular.io/guide/setup-local)
* [Ionic - 6.12.0](https://ionicframework.com/docs/v1/guide/installation.html)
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
$ ionic serve -lab
```
* Mobile Phone Lab: http://localhost:8200
* Localhost: http://localhost:8100
***

<h3><u>Horton Backend</u></h3>

* Create the [Database](https://github.com/johnshields/Repota-App/blob/main/database/REPOTA_DB.sql) in a MySQL Console.
* Edit the [config.ini](https://github.com/johnshields/Repota-App/blob/main/horton/go/config/config.ini) file with your MySQL details.
* Edit the [db_connection.go](https://github.com/johnshields/Repota-App/blob/main/horton/go/config/db_connection.go) as below.
```go
db, err = sql.Open("mysql", fmt.Sprintf("%s:%s@tcp(127.0.0.1:3306)/%s", username, password, dbName))
```
### Open the repository directory in Command-Line and enter:
```bash
$ cd horton
$ go build && go run main.go
```
* http://localhost:8080/api/v1
***

###### END OF HOME