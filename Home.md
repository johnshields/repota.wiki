<p align="center"><img src="https://i.ibb.co/wBQGdvT/repota-App-logo.png"
alt="Repota Logo" width="200" height="200"/>
</p>

# Repota
Repota is designed for automobile technicians to fill out service reports for auto dealerships and rental companies. 
The reports are done in a step by step process. 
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
    * [MySQL - 8.0](https://www.mysql.com/downloads/)

<h3><u>Tools</u></h3>

* OS Name: 
   * [Microsoft Windows 10](https://g.co/kgs/bno4hd)
* JetBrains:
   * [WebStorm IDE - 2020.3](https://www.jetbrains.com/webstorm/download/) 
   * [GoLand IDE - 2020.3](https://www.jetbrains.com/go/download/)
   * [DataGrip IDE - 2020.3](https://www.jetbrains.com/datagrip/download/)
* Postman
  * [Postman v8.0](https://www.postman.com/)

***

# Run the Project
<h3><u>Requirements</u></h3>

* [Git](https://git-scm.com/downloads)
* [Angular - 11.0.4](https://angular.io/guide/setup-local)
* [Ionic - 6.12.0](https://ionicframework.com/docs/v1/guide/installation.html)
* [Golang - 1.15.3](https://golang.org/dl/)

<h3><u>Clone the Project</u></h3>

#### Open a directory of your choice in Command-Line and enter:
```cmd
$ git clone https://github.com/johnshields/Repota-App.git
 ```
***

<h3><u>Repota App</u></h3>

#### Open the repository directory in Command-Line and enter:
```bash
$ cd repota/repotaApp
$ ionic serve
```
* http://localhost:8100/tabs/home
***

<h3><u>Horton Backend</u></h3>

###### `Note` this is only for local use. Horton should already be running on an `AWS Server`.
###### Please contact me directly at `johndshields14@gmail.com` if there are any issues.

###### `Note` to run locally you will have to create the Database in MySQL using the [Database Script](https://github.com/johnshields/Repota-App/blob/main/database/REPOTA_DB.sql).
###### Once the database has been created be sure to go into Horton [HERE](https://github.com/johnshields/Repota-App/blob/main/horton/go/config/db_connection.go) and update the `function` below with your MySQL `username` and `password`.
![Go & MySQL](https://i.ibb.co/Tqmn3Bb/go-mysql.png)

### Open the repository directory in Command-Line and enter:
```bash
$ cd horton
$ go build && go run main.go
```

***

###### END OF HOME