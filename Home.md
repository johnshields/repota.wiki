<img src="https://user-images.githubusercontent.com/26766163/117576734-e7049e80-b0de-11eb-9817-e735f94734d6.png" width="200" alt="Repota Logo">

# Repota
Repota is a service report application for automobile technicians at auto dealerships and rental companies. Technicians can create, review, edit and delete their service reports, with the option to export them to PDF.

# Setup

### Requirements
* Git
* NPM
* Golang
* MySQL
* Docker

#### Clone the Project
```bash
git clone https://github.com/johnshields/repota.git
```

## Repota App
```bash
cd repota/app
npm install
npm start
```
* Localhost: http://localhost:4200

## Horton Backend
Ensure you have done the following:
* Create the Database by running the numbered files in [api/db](https://github.com/johnshields/repota/tree/main/api/db) in order in a MySQL Console.
* Copy [config.ini.example](https://github.com/johnshields/repota/blob/main/api/go/config/config.ini.example) to `config.ini` and edit it with your MySQL details.
* Get an App ID and API key from [Back4App](https://www.back4app.com/database/back4app/car-make-model-dataset) to use their service. (First 10k requests are free).
* Add your App ID and API key into `config.ini`.

```bash
cd repota/api
go mod download
go build && go run main.go
```

Or with Docker:
```bash
cd repota/api
docker build -t horton .
docker run -p 8080:8080 horton
```
* http://localhost:8080/api/v1
