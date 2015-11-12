Tenemos en un documento Index.html con los campos que queremos Validar

`<div class="form-group">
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