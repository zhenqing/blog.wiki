# Overview
The 2 frameworks shared so much similarities, learning one is helping understanding the other. So I put them together and make some comparison.
## Create new Project
|   	|Laravel|  Rails|
|---	|---	|---	|
|new project|composer create-project laravel/laravel project1|rails new project1|
|new scaffold| php artisan generate:scaffold image --fields="title:string,url:string,description:text"  	|bin/rails generate scaffold Image title:string url:string description:text|
|new model|php artisan make:model Article |bin/rails generate model Article title:string text:text|
## Configuration
|   	|Laravel|  Rails|
|---	|---	|---	|
|dependencies|composer.json|Gemfile|
|single|"require": {
        "php": ">=5.5.9",
        "laravel/framework": "5.1.*",
        "pingpong/generators": "~2.0"
    }|gem 'sass-rails', '~> 5.0'|
|group|"require-dev": {
        "fzaninotto/faker": "~1.4",
        "mockery/mockery": "0.9.*",
        "phpunit/phpunit": "~4.0",
        "phpspec/phpspec": "~2.1",
        "laracasts/generators": "^1.1"
    }|group :development, :test do end|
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