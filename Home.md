Welcome to the Laravel wiki!
###  ไม่ต้องการให้ Route ไหนตรวจสอบ CSRF
File : \app\Http\Middleware\VerifyCsrfToken.php

`
protected $except = [
    'getSequence',
];
`


### Generating a New Application Key
`
php artisan key:generate
`

