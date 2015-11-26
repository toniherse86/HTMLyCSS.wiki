```html
<!doctype html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
<style>
	
	[required]{
		border-color:green;
		box-shadow:0px 0px 5px green;}
	
	:invalid{
		border-color:red;
		box-shadow:0px 0px 5px red;
	}
	
	
	
</style>
	
	
	
	
	
</head>
<body>
	
	<table>
		<tr>
			<td>Nombre</td>
			<td><input type = "text" required></td>
		</tr>
		
		<tr>
			<td>Apellido</td>
			<td><input type="text" required></td>
		</tr>
		
		<tr>
			<td>E-mail</td>
			<td><input type="email" placeholder="Ej: info@gmail.com"></td>
		</tr>
		
		<tr>
			<td>Fecha</td>
			<td><input type="date"value="2014-07-02"></td>
		</tr>
		
		<tr>
			<td>Encuesta</td>
			<td><input type="range" max="10" min="1" value="5"></td>
		</tr>
		
		<tr>
			<td>Color</td>
			<td><input type="color"></td>
		</tr>
		
		
	</table>
	
	
	
</body>
</html>