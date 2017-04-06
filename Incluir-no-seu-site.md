Para utilizar o **RightCaptcha** no seu site, siga os passos abaixo:

1. Incluir a linha de chamada do script do Captcha logo antes da tag _</body>_
	**<script src="//rightcaptcha.s3.amazonaws.com/captcha.min.js"></script>**

2. Dentro do seu formulário, adicione a div abaixo no exato local onde você quer que o RightCaptcha apareça na sua página.
	**<div id="pride-captcha"></div>**

**ATENÇÃO**
É necessária a validação no backend antes de processar o formulário. Para isso você deve fazer uma requisição GET para a url **http://www.founders.com.br/rightcaptcha/validateCaptcha.php?rightCaptchaResponse=[CAMPO DO FORMULARIO]** passando o parâmetro **'rightCaptchaResponse'** que foi adicionado ao seu formulário após a resposta do usuário.

[www.rightcaptcha.com](www.rightcaptcha.com)