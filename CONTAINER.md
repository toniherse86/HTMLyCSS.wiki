```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	
	<style>
		
	#container{ width:750px;
			  	height:500px;
			  	margin:15px auto;
			  	border:1px solid black;
			  	background-color:#369;
			  	position:relative;}
			  	
	#primero{ padding:0px 15px 0px 15px;
			  width:220px;
			  background-color:#ccf;
			  top:0px;
			  left:0px;
			  position:absolute;
	}		  	
	
	
	#segundo{ padding:0px 15px 0px 15px;
			  width:220px;
			  background-color:#fcc;
			  top:0px;
			  left:250px;
			  position:absolute;
			  z-index:1;
	}
			  
			  
	#tercero{ padding:0px 15px 0px 15px;
			  width:220px;
			  background-color:#cff;
			  top:0px;
			  left:500px;
			  position:absolute;
	}
		
		
		
		
		
	</style>
	
</head>
<body>
	
	<!--Contenedor:start-->

	<div id="container">
	
	
	<!--primero:start-->
	<div id="primero">
		
		<h1>Primero</h1>
		<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Magni, quae, est, illo, voluptatum molestias accusantium molestiae dolorum dignissimos ab quia necessitatibus inventore quos consectetur eum odio eveniet accusamus soluta tempora?</p>
		
	</div>
	<!--primero:end-->
		

	<!--segundo:start-->
	<div id="segundo">
		<h1>Segundo</h1>
		<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Illo, sequi, perferendis, similique harum perspiciatis earum quibusdam ipsa placeat ducimus facere totam consectetur laborum fugiat molestias neque porro dignissimos minima molestiae.</p>
	</div>
	<!--segundo:end-->
	

	<!--tercero:start-->
	<div id="tercero">
		<h1>Tercero</h1>
		<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Sit, saepe, commodi quos delectus assumenda autem magnam! Nesciunt, cum, reiciendis, rem, quis eligendi totam beatae consectetur modi soluta explicabo eum aliquam.</p>
	</div>
	<!--tercero:end-->
	
	</div>
	<!--Contenedor:end-->
	
</body>
</html>