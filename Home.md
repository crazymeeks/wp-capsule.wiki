# Welcome to the ElocapWP wiki!

> The goal of this library to help WordPress Plugin Developers to use Laravel style ORM.

### Prerequisite
You should have knowledge on PSR-4 Standard, Composer and of course, WordPress Plugin Developer.

### Requirements
1. PSR-4 - Your plugin must in PSR-4 coding standard.
2. Composer
3. PHP 7.x
### Installation
Install this package using composer: composer require composer require crazymeeks/wp-capsule
### Usage
Please make sure you called `plugins_loaded` hook of WordPress to avoid unnecessary errors.  

Use `Crazymeeks\WpCapsule` class.  
```php
<?php

namespace YourNameSpace;

use Crazymeeks\WpCapsule;

class TestClass
{
     public function boot()
     {
         // make sure all activated plugins are loaded successfully
         add_action('plugins_loaded', array($this, 'register'));
     }

     public function register()
     {
           $wpcapsule = new WpCapsule();
           $wpcapsule->createConnection();
     }
}
```
After instantiating `WpCapsule` class, you can now pull data from database. It works very similar like you do with Laravel's ORM.  

**1. Define your Model**  
```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;
class User extends Model
{
     protected $table = 'your_table';

     protected $fillable = ['field1', 'field2'];
}

```
**2. Use the Model somewhere in your class.**
```php
<?php

namespace YourNameSpace\Controllers;

use App\User;
class TestController
{
      public function getData()
      {
              $users = User::all();
              // do whatever you want with $users :)
      }
}

$testController = new TestController();
$testController->getData();
```