ติดตั้ง

`npm install --save babel-register`

จากนั้นสร้างไฟล์ index.js  ไส่โค้ด
`
require('babel-register');
require('./server'); // ตัว รัน express server.js 
`

จากนั้นติดตั้ง es2015
`npm install babel-preset-es2015 --save`

เสริ็จสิ้น เวลาตั้งรัน ก็ให้ไปเริ่มต้นที่ไฟล์ index.js ทีนี้ไฟล์ server.js ของเราก็สามารถเขียน es2015 ได้แล้ง