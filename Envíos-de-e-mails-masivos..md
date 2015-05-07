<?php

function sendEmail($to, $from, $subject, $message) {
 
            $mail = wireMail();
            $mail->to($to)->from($from); // all calls call be chained
            $mail->subject($subject);
            $mail->body($message);
            $mail->bodyHTML($message);
            $mail->send();
}


//if(isset($_POST["go"])) {
if($input->post->asunto){

$municipio= $_POST["municipio"];
$asunto= $_POST["asunto"];
$mensaje= $_POST["mensaje"];



 if (!$municipio) {
      foreach ( $pages->get("template=clientes")->children as $children) {
       // sendEmail( $children->email, 'sjgarrigos@gmail.com', $asunto, $mensaje);
        echo $children->email . "<br />";
    }    
}
else {foreach ( $pages->get("template=clientes")->children("Municipio=$municipio") as $children) {
      //  sendEmail( $children->email, 'sjgarrigos@gmail.com', $asunto, $mensaje);
        echo $children->email . "<br />";



}

}

}

?>    	


<div class="container">
	<div class="row form-group">
		<div class="col-xs-4 col-xs-offset-4 text-center">
			
			    <form action="./" method="post" name="contactform" class="form-horizontal">
                    <p>Municipio</p>
			    	<input type="text" name="municipio" class="form-control">	
                    <p>Asunto</p>
                    <input type="text" name="asunto" class="form-control">
                    <p>Mensaje</p>
                  
                    <textarea name="mensaje" cols="40" rows="10"></textarea>

                    <div class="class">
                    	<button type="submit" name="submit" class="btn btn-primary btn-lg">Enviar</button>
                    </div>
				</form>
		</div>
	</div>
</div>