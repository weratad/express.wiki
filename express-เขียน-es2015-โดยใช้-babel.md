ต้องเปน node v. 6.2.2 ขึ้นไป
----

![express-es2015](https://lh3.googleusercontent.com/O3q3QxdWgmVeSxPulckRiOn2lMC2mB0mdu4JLh_YDvoVvOO3B2LznFSiVFW6Sw6vv1Z9T_k7CPrF9XNh4YHU8rEz_KPXZW-AL_H566r-aIReeMcvNM0Yrob9UJ3XYpcHxfxQg86VaJ4yWLzgD8cSwY8V7T4PO0-ebOdGe0pz3ylfU2UBI-rFK3EMg0zPucuKeub_NBJ9i7BwZCcNjtonaImFywQZIN2-BQIrnFs-O67xW8vNwQ-y52KUYGPuX5DMoHI7feE1_6ALfLjIxl2SzY48epf_ux3kRJybkXA_421-DenWlNIhkXEcTS4JrXzARCWjR2rvWgw8G8jQcPfeyzXMMouvrWxH5_d-8MX_tVW5sV7UGSJnbvUgWrQvKvbgFD5TbVeDA468hJd5wfuRepz_PtNRB_TEg0b-SSS5K8Qv88UIXmW9Wnpc3VMsCbIgGpVaFc3TK_hpSNzKCpNypJlzzl6Wh2pzqZ3a3wIZcxTrHfp1C8uoP5FWRWjSeric7wNJqfjAY8J1RchcrQYmDmFIltnHYBk8YRETAEJ5oy34sbCsLAtQNfTZk58QfAns7pjZSTTTmpCUYW_c-6JIIrqKMKj2iBo=w500-h210-no)

กระบวรการ ติดตั้ง และตั้งค่า
----
1. ติดตั้ง npm babel-register ไปใน package
2. สร้างไฟล์ index.js เพื่อไว้รัน server เป็นอันดับแรก
3. ติดตั้ง npm babel-preset-es2015
4. สร้างไฟล์ .babelrc  เพื่อแสดงโค้ดเป็น es2015 


เข้าไปที่โพลเดอร์โปรเจค
พิมคำสั่ง
`npm install --save babel-register`


จากนั้นสร้างไฟล์ index.js  ไส่โค้ด
`
require('babel-register');
require('./server'); // ตัว รัน express server.js 
`

จากนั้นติดตั้ง es2015
`npm install babel-preset-es2015 --save`

สร้างไฟล์ .babelrc ไส่โค้ด
`
{
  "presets": ["es2015"]
}
`

เสริ็จสิ้น เวลาตั้งรัน ก็ให้ไปเริ่มต้นที่ไฟล์ index.js เช่น node index.js แทนการรัน server.js 
 ทีนี้ไฟล์โปรเจค ของเราก็สามารถเขียน es2015 ได้แล้ว

----
ตัวอย่างโครงสร้างไฟล์ เมื่อติดตั้งเรียบร้อย
![test](https://lh3.googleusercontent.com/2Uy0DEfy8JXjT2FWgzzqZO4mUGgLvPImdsJZOo-mj1qsrZDfOXwXZwPXYgVLESTrAc8j-S_ymY-lzFISyY24x2UPJnSbL9G0Nr_3aAv1T_wdVOdExABTiCSBnz0lf9QTOV-NzEkRgGsk6VJcktqrub3rzRP4HQuW3JSRs5WLjc0N27VmF5P4R_3RGTS1pucgyA4V-aI80sxu_cXAirxE3LeOIpsu-Lmp4kpNkM-4Vwy8YCwMcAhyKWHM3kFA5ghoo4nv5JFIVbsY-6CpvpsFOXBO3JwRHHUeD9XiOJ1pLRXzDCm8_XPAnYttSa9nFqXNgnIXoxGY_1GKDkIJlVHmG6U5xb5zhdYRctrZ9KAvUFYPlt8nOj_fZdFWdaq9VaRY71BzzAMhvC9mlrqjGYQe4a12G2wpwgErW4pkYNgu8FgnnMtElCpRIajTixSumY32gAq54UFi0GlNcHFlSLKwloj606BDAdddc93xTGyDvvzlDh7XFdtCGrCBY4NoApLuBVVBsXXWIz2IjapQSc82nLWd_ZNbwu3J3iu-W9jFs4QchRRFXbrk-miIchtj6ZkpeEf1VlhqXYj0LX9cZ0Iju7sKTxyVoAk=w345-h384-no)