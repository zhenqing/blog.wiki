# Overview
The 2 frameworks shared so much similarities, learning one is helping understanding the other. So I put them together and make some comparison.
## Create new Project
|   	|Laravel|  Rails|
|---	|---	|---	|
|new project|composer create-project laravel/laravel project1|rails new project1|
|new scaffold| php artisan generate:scaffold image --fields="title:string,url:string,description:text"  	|bin/rails generate scaffold Image title:string url:string description:text|
|new model|php artisan make:model Article |bin/rails generate model Article title:string text:text|
## Project Structure
## Routing
## Database
### Migrating
### Relationship
### Seeding
### Validating
## Controller
## View
### Syntax
### Layout
### Assets
## Console
## Authentication
## Testing