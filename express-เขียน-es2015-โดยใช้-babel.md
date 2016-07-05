![express-es2015](https://lh3.googleusercontent.com/O3q3QxdWgmVeSxPulckRiOn2lMC2mB0mdu4JLh_YDvoVvOO3B2LznFSiVFW6Sw6vv1Z9T_k7CPrF9XNh4YHU8rEz_KPXZW-AL_H566r-aIReeMcvNM0Yrob9UJ3XYpcHxfxQg86VaJ4yWLzgD8cSwY8V7T4PO0-ebOdGe0pz3ylfU2UBI-rFK3EMg0zPucuKeub_NBJ9i7BwZCcNjtonaImFywQZIN2-BQIrnFs-O67xW8vNwQ-y52KUYGPuX5DMoHI7feE1_6ALfLjIxl2SzY48epf_ux3kRJybkXA_421-DenWlNIhkXEcTS4JrXzARCWjR2rvWgw8G8jQcPfeyzXMMouvrWxH5_d-8MX_tVW5sV7UGSJnbvUgWrQvKvbgFD5TbVeDA468hJd5wfuRepz_PtNRB_TEg0b-SSS5K8Qv88UIXmW9Wnpc3VMsCbIgGpVaFc3TK_hpSNzKCpNypJlzzl6Wh2pzqZ3a3wIZcxTrHfp1C8uoP5FWRWjSeric7wNJqfjAY8J1RchcrQYmDmFIltnHYBk8YRETAEJ5oy34sbCsLAtQNfTZk58QfAns7pjZSTTTmpCUYW_c-6JIIrqKMKj2iBo=w500-h210-no)

กระบวรการ ติดตั้ง และตั้งค่า
----
1. ติดตั้ง npm babel-register ไปใน package
2. สร้างไฟล์ index.js เพื่อไว้รัน server เป็นอันดับแรก
3. สร้างไฟล์ .babelrc  เพื่อแสดงโค้ดเป็น es2015 


เข้าไปที่โพลเดอร์โปรเจค
พิมคำสั่ง
`npm install --save babel-register`
----

จากนั้นสร้างไฟล์ index.js  ไส่โค้ด
`
require('babel-register');
require('./server'); // ตัว รัน express server.js 
`

จากนั้นติดตั้ง es2015
`npm install babel-preset-es2015 --save`

เสริ็จสิ้น เวลาตั้งรัน ก็ให้ไปเริ่มต้นที่ไฟล์ index.js ทีนี้ไฟล์ server.js ของเราก็สามารถเขียน es2015 ได้แล้ง