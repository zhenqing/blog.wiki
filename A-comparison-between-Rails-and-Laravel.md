# Overview
The 2 frameworks share so much similarities, learning one is helping understanding the other. So I put them together and make some comparison.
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
|single|"require": {"php": ">=5.5.9","laravel/framework": "5.1.*","pingpong/generators": "~2.0"}|gem 'sass-rails','~> 5.0'|
|group|"require-dev": {"fzaninotto/faker": "~1.4","mockery/mockery": "0.9.*","phpunit/phpunit": "~4.0","phpspec/phpspec": "~2.1","laracasts/generators": "^1.1"}|group :development, :test do end|
## Routing
|   	|Laravel|  Rails|
|---	|---	|---	|
|routing file|app\Http\routes.php|config\routes.rb|
|regular routes|Route::get('/images','ImagesController@index');| get 'products/:id' => 'catalog#view'|
|resources|Route::resource('articles','ArticleController');|resources :products|
|root|Route::get('/', function () {return view('welcome');});|root 'welcome#index'|
|alias|Route::get('foo/{id?}', ['uses' => 'FooController@method', 'as' => 'name']);|get 'products/:id/purchase' => 'catalog#purchase', as: :purchase|
## Helper Method
|   	|Laravel|  Rails|
|---	|---	|---	|
|link|"require": {"laravelcollective/html": "~5.0"}composer update 'providers' =['Collective\Html\HtmlServiceProvider',], 'aliases' => ['Form' => 'Collective\Html\FormFacade','Html' => 'Collective\Html\HtmlFacade',],||
|link_to|{!!link_to('images/'.$image->id.'/show','Show')!!}|<%= link_to 'Edit', edit_image_path(image) %><%= link_to 'Destroy', image, method: :delete, data: { confirm: 'Are you sure?' } %>|
## Database
|   	|Laravel|  Rails|
|---	|---	|---	|
|config file|config\database.php|config\database.yml|
|config|'connections' => ['sqlite' => ['driver'   => 'sqlite','database' => storage_path('database.sqlite'),'prefix'   => '',],]|development:<<: *default database: db/development.sqlite3|
|folder|database\factories,migrations,seeds|db\migrate,schema.rb,seeds.rb|
### Migrating
|   	|Laravel|  Rails|
|---	|---	|---	|
|command|php artisan make:migration create_users_table --create=users|bin/rails generate migration CreateProducts name:string|
|import|use Illuminate\Database\Schema\Blueprint;use Illuminate\Database\Migrations\Migration;||
|class|class CreateUsersTable extends Migration|class CreateImages < ActiveRecord::Migration|
|up|Schema::create('users', function (Blueprint $table) { $table->increments('id'); $table->string('name'); $table->string('email')->unique(); $table->string('password', 60); $table->rememberToken(); $table->timestamps(); });|create_table :images do |t| t.string :title t.string :url t.text :description t.timestamps null: false end|
|down|Schema::drop('users');|Product.delete_all|
|persistence|php artisan migrate|rake db:migrate|
|rollback|php artisan migrate:rollback|bin/rake db:rollback bin/rake db:rollback STEP=3|
|rollback all|php artisan migrate:reset|rake db:drop db:setup|
|rollback&run|php artisan migrate:refresh|bin/rake db:migrate:redo STEP=3|
### Model
|   	|Laravel|  Rails|
|---	|---	|---	|
|path|app|app\models|
|import|use Illuminate\Database\Eloquent\Model;||
|class|class Image extends Model|class Article < ActiveRecord::Base|
### Relationship
|   	|Laravel|  Rails|
|---	|---	|---	|
|many-to-one|public function user(){return $this->belongsTo('App\User');}|belongs_to :customer|
|one-to-many| public function comments() { return $this->hasMany('App\Comment'); }|has_many :articles, dependent: :destroy|
|one-to-one| public function phone() { return $this->hasOne('App\Phone'); }|has_one :account|
|many-to-many intervening model| public function posts() { return $this->hasManyThrough('Post', 'User'); } |has_many :patients, through: :appointments has_many :physicians, through: :appointments|
|many-to-many direct|public function roles() { return $this->belongsToMany('App\Role'); }|has_and_belongs_to_many :parts|
|eager loading N + 1 query problem|foreach (Book::with('author')->get() as $book){ echo $book->author->name;}$books = Book::with('author.contacts')->get();|has_many :orders, -> { includes :line_items }clients = Client.includes(:address).limit(10) Article.includes(:category, :comments) Article.includes(:comments).where(comments: { visible: true })|
### Query
|   	|Laravel|  Rails|
|---	|---	|---	|
|scope| public function scopeDone($query) { return $query->where('done', 1); } $completedTasks = Task::done()->get();|scope :published, -> { where(published: true) } category.articles.published|
### Seeding
|   	|Laravel|  Rails|
|---	|---	|---	|
|file|database/seeds/DatabaseSeeder.php|db/seeds.rb|
|code|class ImagesTableSeeder extends Seeder public function run() { Image::truncate(); Image::create([ 'title'=>'peach flower', 'url'=>'peach_flower', 'description'=>'beautiful on the branch' ]); } $this->call(ImagesTableSeeder::class);  DB::table('users')->insert([ 'name' => str_random(10), 'email' => str_random(10).'@gmail.com', 'password' => bcrypt('secret'), ]);|5.times do |i| Product.create(name: "Product ##{i}", description: "A product.")end|
|factory| factory(App\User::class, 50)->create()->each(function($u) { $u->posts()->save(factory(App\Post::class)->make()); });||
|command|php artisan make:seeder UserTableSeeder php artisan db:seed --class=UserTableSeeder php artisan migrate:refresh --seed|rake db:seed|
### Pagination
|   	|Laravel|  Rails|
|---	|---	|---	|
### Mass Assignment
|   	|Laravel|  Rails|
|---	|---	|---	|
|whitelist|protected $fillable = ['title','url','description',];| attr_accessible :first, :last, :email attr_accessible :can_fire_missiles, :as => :admin|
|blacklist|protected $guarded = ['price'];|attr_protected :can_fire_missiles|
### Validating
|   	|Laravel|  Rails|
|---	|---	|---	|
||public function store(Request $request){ $this->validate($request, [ 'title' => 'required|unique:posts|max:255', 'body' => 'required', ]); }|class Person < ActiveRecord::Base validates :name, :login, :email, presence: true end validates :name, length: { minimum: 2 }|
|display error|@if (count($errors) > 0) <div class="alert alert-danger"> <ul> @foreach ($errors->all() as $error) <li>{{ $error }}</li> @endforeach </ul> </div>@endif| <% if flash[:error] -%> <p class='error'><%=h flash[:error] %></p> <% end -%> <% if flash[:notice] -%> <p class='notice'><%=h flash[:notice] %></p> <% end -%>|
||||
### Request
|   	|Laravel|  Rails|
|---	|---	|---	|
|command|php artisan make:request StoreBlogPostRequest||
|request|use todoparrot\Http\Requests\Request;||
|superclass|class ContactFormRequest extends Request||
|authorize| public function authorize(){return false;}||
|rules|public function rules(){return ['name' => 'required','email' => 'required|email','message' => 'required',];}||
## Controller
|   	|Laravel|  Rails|
|---	|---	|---	|
|path|app\Http\Controllers\ImagesController.php|app\controllers\images_controllers.rb|
|class|class ImagesController extends Controller|class ImagesController < ApplicationController|
|before action| public function __construct() { // Always run csrf protection before the request when posting $this->beforeFilter('csrf', array('on' => 'post')); // Here's something that happens after the request $this->afterFilter(function() { // something }); }|before_action :set_image, only: [:show, :edit, :update, :destroy]|
## View
### Syntax
|   	|Laravel|  Rails|
|---	|---	|---	|
|echo|{{ }}{!! !!}|<%= %>|
|condition|@if() @elseif @else @endif @unless @endunless|<% if %><% else %><% end %>|
|loop|@for @endfor @foreach($images as $image) @endforeach @while @endwhile|<% @images.each do |image| %><% end %>|
### Layout
|   	|Laravel|  Rails|
|---	|---	|---	|
|file|resources\views\layouts\mater.blade.php|app\views\layouts\application.html.erb|
|extend|@extends('layouts.images')||
|yield|@yield('content')|<%= yield %>|
|define|@section('content')@stop||
|include|@include('view.name')|_form.html.erb <%= render 'form' %>|
### Forms
|   	|Laravel|  Rails|
|---	|---	|---	|
|form tag|{{ Form::open(array('url' => 'foo/bar')) }}{{ Form::close() }}|<%= form_for(@image) do |f| %><% end %>|
|field|echo Form::label('email', 'E-Mail Address');echo Form::text('email', 'example@gmail.com');Form::password Form::email Form::file Form::checkbox Form::number Form::date|<div class="field"><%= f.label :title %><br><%= f.text_field :title %></div><%= check_box_tag(:pet_dog) %><%= label_tag(:pet_dog, "I own a dog") %><%= radio_button_tag(:age, "child") %><%= date_field(:user, :born_on) %><%= range_field(:product, :discount, in: 1..100) %>|
|submit|Form::submit('Click Me!');|<%= f.submit %>|
|model binding|echo Form::model($user, array('route' => array('user.update', $user->id)))||
### Assets
|   	|Laravel|  Rails|
|---	|---	|---	|
|folder||app/assets/images,app/assets/javascripts,app/assets/stylesheets|
|file||application.js,application.css|
|external||vendor/assets/javascripts,vendor/assets/stylesheets|
|include||*= require_tree . *= require bootstrap *= require_self|
### error&message
|   	|Laravel|  Rails|
|---	|---	|---	|
|error|<ul>@foreach($errors->all() as $error)<li>{{ $error }}</li>@endforeach</ul>|<% if @image.errors.any? %><div id="error_explanation"><%= pluralize(@image.errors.count, "error") %> prohibited this image from being saved<ul><% @image.errors.full_messages.each do |message| %><li><%= message %></li><% end %></ul></div><% end %>|
## Console
|   	|Laravel|  Rails|
|---	|---	|---	|
|command|php artisan tinker|rails console|
||App\Project::count();|Movie.where("total_gross >= ?", 100000000).order(:title)|
|||rails dbconsole|
|||helper.number_to_currency(1.50)|
|||helper.title_tag(Movie.first)|
|||rails console production|
|embeded in page||<% console%>|
## Authentication
|   	|Laravel|  Rails|
|---	|---	|---	|
||||
||||
||||
## Testing
|   	|Laravel|  Rails|
|---	|---	|---	|
||||
||||
||||