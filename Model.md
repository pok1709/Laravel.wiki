### Table ที่มี ID ที่ไม่เป็น Auto Increment
`public $incrementing = false;`

### Table ที่ไม่มี Field create_dt และ update_dt
`public $timestamps = false;`

### กำหนด Primary Key เอง หากไม่มี Filed ID
`protected $primaryKey = ['sequence_code'];`

### กำหนดชื่อ Table เอง
`public $table = 'eform_al1706_opportunity_report';`