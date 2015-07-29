Laravel offers an amazing Auth system out of the box. http://laravel.com/docs/5.1/authentication

Of course we don't want to lose those abilities in our applications. This packages supplies a UserProvider for Doctrine.

Start with changing the driver to `doctrine` in `config/auth.php`

```php
'driver' => 'doctrine',
```

Your `User` entity has to implement `Illuminate\Contracts\Auth\Authenticatable`. You can import `Brouwers\LaravelDoctrine\Auth\Authenticatable` as trait to have a bit of a short cut.

```php
<?php

use Doctrine\ORM\Mapping as ORM;
use Brouwers\LaravelDoctrine\Auth\Authenticatable;
use Illuminate\Contracts\Auth\Authenticatable as AuthenticatableContract;

/**
 * @ORM\Entity
 * @ORM\Table(name="users")
 */
class User implements AuthenticatableContract
{
   use Authenticatable;

    /**
     * @ORM\Id
     * @ORM\GeneratedValue
     * @ORM\Column(type="integer")
     */
    protected $id;

    /**
     * @ORM\Column(type="string")
     */
    protected $email;
}
```

You can login with Doctrine entities now.

## Password reminders

If you want to use the Password reminder functionality, you will have to swap the PasswordResetServiceProvider in `config/app.php` by `Brouwers\LaravelDoctrine\Auth\Passwords\PasswordResetServiceProvider`.

Your entity will have to implement `Illuminate\Contracts\Auth\CanResetPassword`. This package supplies a `Brouwers\LaravelDoctrine\Auth\CanResetPassword` trait to make thing easier.

`getEmailForPasswordReset` does assume you have a `$email` property in your class. If this is different in your application, it's better not to use the trait.