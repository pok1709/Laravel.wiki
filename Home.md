Welcome to the Laravel wiki!
# ไม่ต้องการให้ Route ไหนตรวจสอบ CSRF
**********File********** _____\app\Http\Middleware\VerifyCsrfToken.php_____

`
protected $except = [
    'getSequence',
];
`
      