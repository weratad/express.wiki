1.เริ่มต้อง ติดตั้ง
redis ภายในเครื่องก่อน

2.พิมพ์คำสั่ง ติดตั้ง redis ในโปรเจค
`npm install redis --save`

3.พิมพ์คำสั่ง ติดตั้ง express-redis-cache
`npm install express-redis-cache --save`

4. ในไฟล์ server.js เพิ่มเชื่อมต่อ redis กับ โปรเจค port และ ip
`
var redis = require('redis').createClient('6379', '127.1.0.1');
`

5. กำหนด cache เชือมกับ redis
`cache = require('express-redis-cache')({client: redis});`

6. ตั้งค่า cache
`app.set('cache', cache);`

ตัวอย่างโค้ดเต็ม
`var compression = require('compression');

var express = require('express');

var app = express();

var path = require('path');


app.set('view engine', 'pug');


var redis = require('redis').createClient('6379', '127.1.0.1'),

    cache = require('express-redis-cache')({client: redis});

app.set('cache', cache);


//app.use(compression());


 cache.on('message', function(message){

        	console.log(message);

    	});


app.use(express.static('public'));

app.get('/user/:userid',
   function(req, res, next){
        // entry name is `cache.prefix + 'home.' = req.params.page`
        res.express_redis_cache_name = 'user-' + req.params.userid;
        next();
   },
   cache.route({ expire: 5000  }), // entry name is cache.prefix + 'home'
   function (req, res)  { 
   		res.send('Welcome to my app! 88');
   }
 );
app.get('/',
  cache.route({ expire: 5000  }), // cache will expirate after 5000s
  function (req, res)  {
  	res.sendFile(path.join(__dirname + '/index.html'));
  }
);
app.get('/home.html',
  cache.route({ expire: 5000,type: 'text/plain'  }), // cache will expirate after 5000s
  function (req, res)  {
  	res.render('index', { title: 'Hey', message: 'Hello there!'});
  }
);

/*app.get('/', 
     cache.route({name : 'index', type: 'text/plain'  }),
	function(req, res) {
		console.log('prefix', cache.index);
    	res.sendFile(path.join(__dirname + '/index.html'));
});*/


app.listen(80, function () {
  console.log('Example app listening on port 80!');
});`