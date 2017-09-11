Welcome to the Laravel wiki!
###  ไม่ต้องการให้ Route ไหนตรวจสอบ CSRF
File : \app\Http\Middleware\VerifyCsrfToken.php

`
protected $except = [
    'getSequence',
];
`

###  Model ของ Table ที่ไม่มี field create_dt และ update_dt
`public $timestamps = false;`