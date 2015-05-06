Esta es la dirección web para envío de e-mail para instalar en processwire: https://processwire.com/talk/topic/5704-wiremailsmtp/page-3?hl=wiremailsmtp

Ó bien ésta otra: http://processwire.com/talk/topic/5704-module-wiremailsmtp/

Creamos una carpeta clientes.php e incluimos el formulario para envío masivo de email:

<?php 

function sendEmail($to,$from, $subject, $message){

              $mail = wireMail();
              $mail ->to($to)->from($from); // all calls call be chained
              $mail->subject($subject);
              $mail->body($message);
              $mail->send();

}

 ?>