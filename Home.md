<p align="center"><img src="https://i.ibb.co/wBQGdvT/repota-App-logo.png"
alt="Repota Logo" width="200" height="200"/>
</p>

##### John Shields - G00348436
The Wiki for my `Final Year Project`. <br>
The Project is an `Application` titled `Repota`.

***

## Development Environment 
#### Frameworks and Languages
##### The App
* Repota App
    * [Angular - 11.0.4](https://angular.io/guide/setup-local)
    * [Ionic](https://ionicframework.com/docs/angular/overview)
* Horton Backend
    * [Golang - 1.15.3](https://golang.org/dl/)
* Database
    * [MySQL - 8.0](https://www.mysql.com/downloads/)

#### Tools    
* OS Name: Microsoft Windows 10
* [WebStorm IDE](https://www.jetbrains.com/webstorm/) <!-- UPDATE VERSION NUM -->
* [GoLand IDE](https://www.jetbrains.com/go/promo/?gclid=CjwKCAiAu8SABhAxEiwAsodSZPUIwFJVbbcGHHmHziVnMvNi1GfDlD53XpDVg1eFatplVa-yjxyeYxoCaZUQAvD_BwE) <!-- UPDATE VERSION NUM -->

***

# Run the Project
### Requirements
* [Git](https://git-scm.com/downloads)
* [Angular - 11.0.4](https://angular.io/guide/setup-local)
* [Golang - 1.15.3](https://golang.org/dl/)

### Clone the Project
### Open a directory of your choice in Command-Line and enter:
```cmd
$ git clone https://github.com/johnshields/AP-MD-FYP.git
 ```

### Repota App
### Open the repository directory in Command-Line and enter:
```bash
$ cd repota/repotaApp
$ ionic serve
```

### Horton Backend
###### Note this is only for local use Horton should already be running on an AWS Server.
###### Please contact me directly at [johndshields14@gmail.com]() if there are any issues.
### Open the repository directory in Command-Line and enter:
```bash
$ cd horton
$ go build && go run main.go
```
***
###### Note to run locally you will have to create the Database in MySQL using the [Database Script](https://github.com/johnshields/AP-MD-FYP/blob/main/database/repotaAppDB.sql).
###### Once the database has been created be sure to update the `function` below.
![Go & MySQL](https://i.ibb.co/0C7ZxCc/go-mysql.png)
***

###### END OF HOME