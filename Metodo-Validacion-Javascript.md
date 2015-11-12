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

Debemos usar el siguiente archivo [Validacion.js](https://github.com/Norkut/Norkut/blob/master/validacion.js) que es el que contiene las validaciones. 

Ahora en nuestro documento main.js se le asignará al submit del formulario, la función ValidaFormulario que se encuentra en el archivo que hemos dispuesto, debemos obtener el form que contiene los campos a validar y luego pasarlo a a función ValidaFormulario.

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
Por último en nuestro  documento html debemos llamar a nuestros archivos js

`




         <script src="js/jquery.min.js"></script>
	     <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
	     <script src="js/validacion.js"></script>
	     <script src="js/main.js"></script>






`

Para concluir debemos siempre tener en cuenta que nuestros campos de texto tienen que tener siempre la propiedad type porque es la que va a indicar el tipo de variable con el cual se está trabajando en el input, también agregarle el data-validation, ya que con este se puede saber que tipo de expresión regular se requiere validar en el campo, y por último recordar que todos los input que se quieran validar deben estar dentro de un mismo form.