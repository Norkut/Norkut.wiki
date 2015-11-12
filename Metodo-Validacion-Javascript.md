Tenemos en un documento Index.html con los campos que queremos Validar

`








              <div class="form-group">
			    <label for="exampleInputEmail1">Solo Requerido</label>
			    <input type="text" class="form-control" id="requerido" name="requerido">
			  </div>

			  <div class="form-group">
			    <label for="exampleInputEmail1">Solo letras sin bloqueo</label>
			    <input type="text" data-validation="letras" class="form-control" id="letras" name="letras">
			  </div>

			  <div class="form-group">
			    <label for="exampleInputEmail1">SOLO letras</label>
			    <input type="text" data-validation="sololetras"  class="form-control" id="letras2" name="letras2">
			  </div>

			  <div class="form-group">
			    <label for="exampleInputEmail1">Solo números</label>
			    <input type="text" data-validation="numeros" class="form-control" id="numeros" name="numeros">
			  </div>

			  <div class="form-group">
			    <label for="exampleInputEmail1">Solo email</label>
			    <input type="text" data-validation="email" class="form-control" id="email" name="email">
			  </div>

			  <div class="form-group">
			    <label for="exampleInputEmail1">Solo fecha</label>
			    <input type="text" data-validation="fecha" class="form-control" id="fecha" name="fecha">
			  </div>

			  <div class="form-group">
			    <label for="exampleInputEmail1">RIF</label>
			    <input type="text" data-validation="rif" class="form-control" id="rif" name="rif">
			  </div>

			  <div class="form-group">
			    <label for="exampleInputEmail1">Cédula</label>
			    <input type="text" data-validation="ced" class="form-control" id="ced" name="ced">
			  </div>

			  <button id="btn-enviar" type="submit" class="btn btn-default">Enviar</button>
`

Creamos un archivo js para validar los campos, lo vamos a llamar validación, dentro de el creamos una función y la llamamos ValidaFormulario

`function ValidaFormulario(){}` 

Dentro de esa función agregaremos nuestras validaciones, pero antes debemos obtener la cantidad de inputs para crear un array de esa longitud y debemos crear variables que contengan las expresiones regulares, para eso hacemos lo siguiente:

`






    function ValidaFormulario(){
	
	var estaValidado = false;

	//Se obtiene la cantidad de inputs para crear un array de esa longitud.
	var inputs = $("#form").find(':input[type=text], :input[type=number]').length;
	var cantidadInputs = new Array(inputs);


	/*EXPRESIONES REGULARES*/
	var sinEspacios = /^\s+|\s+$/;    //No admite espacios en blanco.
	var numeros = /^\d+$/;		 //Solo admite números, al menos 1.
	var soloFecha = /^([0][1-9]|[12][0-9]|3[01])(\/|-)([0][1-9]|[1][0-2])\2(\d{4})$/;  //Validacion de fecha con formato dd/mm/aaaa || dd-mm-aaaa
	var letrasCaracteres = /^[a-zA-Z_áéíóúñ\s]+$/;
	var soloEmail = /[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,4}/;
	var cedula = /^([VEJG]\d{7,8})$/;
	var rif = /^[JGVEP][-][0-9]{8}[-][0-9]$/;
	
	var iteracion = 0;}`


Ahora que tenemos los campos en un array y las expresiones regulares, tenemos que recorrer el array para validar campo por campo, la primera validación que hacemos es la de los campos requeridos.

`           



       $(form).find(':input[type=text], :input[type=number]').each(function() {
    	var campo = this;
    	
    	/*VERIFICAMOS CAMPOS REQUERIDOS, SIN ESPACIOS EN BLANCO.*/
    	if(campo.value == null || campo.value.length == 0 || sinEspacios.test(campo.value)){
    		
    		if($('#'+campo.id+'+ span').hasClass("msj"))
				cantidadInputs[iteracion] = false;
			else
				$('#'+campo.id).after('<span class="msj">Campo requerido. No admite espacios en blanco.</span>');
				cantidadInputs[iteracion] = false;
			
    	}else{
    		$('#'+campo.id+'+ span').html("");
    		cantidadInputs[iteracion] = true;
    	}
       });



`

Ahora creamos una variable que captura el tipo de validación, y de acuerdo a ese tipo de validación con un switch validamos los campos según el tipo de validación capturada en la variable.

`




     switch(tipoValidacion){

    		case "numeros" :
    				if(!numeros.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Solo se permiten números.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Solo se permiten números.</span>');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;

    		case "letras" :
    				if(!letrasCaracteres.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Solo se permiten letras.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Solo se permiten letras.');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;



    		case "fecha" :
    				if(!soloFecha.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Ingrese un formato de fecha válida.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Ingrese un formato de fecha válida.</span>');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;

    		case "email" :
    				if(!soloEmail.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Ingrese un email válido.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Ingrese un email válido.</span>');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;

    		case "ced" :
    				if(!cedula.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Ingrese una número de cédula válido.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Ingrese una número de cédula válido.</span>');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;


    		case "rif" :
    				if(!rif.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Ingrese un RIF válido.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Ingrese un RIF válido.</span>');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;

    	}

    	iteracion++;

`

Al final verificamos si cada input fue validado correctamente retornando false en caso de haber ocurrido un problema o retornando true con un alert indicando que todo salió como se esperaba.

`



    for (var x = 0; x < cantidadInputs.length; x++) {
		if (cantidadInputs[x] == false) {
			return false;
		}
	}

	alert("FORMULARIO VALIDADO CORRECTAMENTE");
	return true;
`

Al final la función ValidaFormulario quedaría de la siguiente forma:

`




    function ValidaFormulario(form){
	var estaValidado = false;

	//Se obtiene la cantidad de inputs para crear un array de esa longitud.
	var inputs = $(form).find(':input[type=text], :input[type=number]').length;
	var cantidadInputs = new Array(inputs);


	/*EXPRESIONES REGULARES*/
	var sinEspacios = /^\s+|\s+$/;    //No admite espacios en blanco.
	var numeros = /^\d+$/;		 //Solo admite números, al menos 1.
	var soloFecha = /^([0][1-9]|[12][0-9]|3[01])(\/|-)([0][1-9]|[1][0-2])\2(\d{4})$/;  //Validacion de fecha con formato dd/mm/aaaa || dd-mm-aaaa
	var letrasCaracteres = /^[a-zA-Z_áéíóúñ\s]+$/;
	var soloEmail = /[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,4}/;
	var cedula = /^([VEJG]\d{7,8})$/;
	var rif = /^[JGVEP][-][0-9]{8}[-][0-9]$/;
	
	var iteracion = 0;
	
	//Se obtiene el objeto de cada input del formulario elegido e itero validando cada uno de ellos.

	$(form).find(':input[type=text], :input[type=number]').each(function() {
    	var campo = this;
    	
    	/*VERIFICAMOS CAMPOS REQUERIDOS, SIN ESPACIOS EN BLANCO.*/
    	if(campo.value == null || campo.value.length == 0 || sinEspacios.test(campo.value)){
    		
    		if($('#'+campo.id+'+ span').hasClass("msj"))
				cantidadInputs[iteracion] = false;
			else
				$('#'+campo.id).after('<span class="msj">Campo requerido. No admite espacios en blanco.</span>');
				cantidadInputs[iteracion] = false;
			
    	}else{
    		$('#'+campo.id+'+ span').html("");
    		cantidadInputs[iteracion] = true;
    	}

    	/*Se Obtiene el tipo de validacion que requiere el campo*/
    	var tipoValidacion = $('#'+campo.id).attr('data-validation');
    

    	switch(tipoValidacion){

    		case "numeros" :
    				if(!numeros.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Solo se permiten números.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Solo se permiten números.</span>');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;

    		case "letras" :
    				if(!letrasCaracteres.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Solo se permiten letras.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Solo se permiten letras.');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;



    		case "fecha" :
    				if(!soloFecha.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Ingrese un formato de fecha válida.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Ingrese un formato de fecha válida.</span>');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;

    		case "email" :
    				if(!soloEmail.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Ingrese un email válido.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Ingrese un email válido.</span>');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;

    		case "ced" :
    				if(!cedula.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Ingrese una número de cédula válido.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Ingrese una número de cédula válido.</span>');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;


    		case "rif" :
    				if(!rif.test(campo.value)){
    					if($('#'+campo.id+'+ span').hasClass("msj")){
    						if($('#'+campo.id+'+ span').html() == ""){ 
    							$('#'+campo.id+'+ span').html("Ingrese un RIF válido.");	
    						}
    						cantidadInputs[iteracion] = false;
    					}else{
    						$('#'+campo.id).after('<span class="msj">Ingrese un RIF válido.</span>');
    						cantidadInputs[iteracion] = false
    					}
    				}else{
    					$('#'+campo.id+'+ span').html("");
    					cantidadInputs[iteracion] = true;
    				}
    		break;

    	}

    	iteracion++;
    });
    
	//Se verifica si cada input fue validado correctamente.
	for (var x = 0; x < cantidadInputs.length; x++) {
		if (cantidadInputs[x] == false) {
			return false;
		}
	}

	alert("FORMULARIO VALIDADO CORRECTAMENTE");
	return true;
    }




`

Ahora debemos crear un documento main.js que es el que asignará al submit del formulario a la función que hemos creado, esto apenas se abra el el archivo html con los campos que queremos validar. 

Quedaría de la siguiente forma:

`




    $(document).ready(function(){
	var formulario = $('#form-tabs');	

	$(formulario).submit(function(e){
		//Devuelve true o false si el formulario está validado.
		if(!ValidaFormulario(formulario))
			alert("Hay errores en algunos campos de formulario, por favor revise sus datos.");
		
		return ValidaFormulario(formulario);
	});

    });



`
Por último en nuestro documento Html llamar a nuestros archivos js

`




         <script src="js/jquery.min.js"></script>
	     <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
	     <script src="js/validacion.js"></script>
	     <script src="js/main.js"></script>






`

Para concluir debemos siempre tener en cuenta que nuestros campos de texto tienen que tener siempre la propiedad type porque es la que va a indicar el tipo de variable con el cual se está trabajando en el input, también agregarle el data-validation, ya que con este se puede saber que tipo de expresión regular se requiere validar en el campo