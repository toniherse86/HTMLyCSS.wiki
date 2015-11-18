```html
<!doctype html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<title> Layout </title>
	<style>
		body{ background-color:#05A9E8; color:#000000; font-family: "Trebuchet MS", Arial, "Times New Roman"; Font-size:1em;}
		#wrapper{ background-color:white; margin:60px auto; width:900px;height:1024px;}
		#header{ background-color:#EC1E47; height:100px; width:900px;}
		#navigation{background-color:#9B940B; height:20px; width:900px;}
		#menu{background-color:#7DE817; height:700px;width:200px;float:left;}
		#content{background-color:#E5E9EC; height:700px; width:700px;}
	 	#footer{background-color:#1C589B; height:210px; width:900px;}
		
		
	</style>
</head>
<body>

<!--Contenedor principal:start -->
	
	<div id="wrapper">

<!--cabecera:start -->
	
	<div id="header">
	
		Cabecera	

	</div>

<!--cabecera:end -->

<!--navigation:start -->

	<div id="navigation">

		Navegacion	

	</div>
	
<!--navigation:end -->

<!--Menu:start -->
	
	<div id="menu">
		
		Menu
		
	</div>
	
<!--Menu:end -->

<!--Content:start -->

	<div id="content">
	
		Contenido
		
	</div>

<!--Content:end -->	

<!--Footer:start -->	

	<div id="footer">
	
		Pie
	

	</div>
<!--Footer:end -->	
	
	</div>
<!--Contenedor principal:end -->
	
</body>
</html>