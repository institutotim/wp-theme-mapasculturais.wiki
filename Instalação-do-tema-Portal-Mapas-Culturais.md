Para habilitar o tema Portal Mapas Culturais, siga os passos:

* Baixe o arquivo zip com o conteúdo deste repositório;
* Descompacte o arquivo na pasta wp-content/themes da sua instalação Wordpress;
* Adicione o chave de API do plug-in Advanced Custom Fiels no arquivo `wp-config.php`:  
```
...
define('WP_DEBUG', false);
define('ACF_PRO_KEY', '<YOUR_ACF_API_KEY>');
...
```
* Logue como um admin no painel de controle do Wordpress (`/wp-admin`);
* Haverá um aviso sugerindo a instalação do plug-in ACF e Mailchimp, instale todos;
* Crie uma estrutura de menus para o cabeçalho e rodapé na opção "Aparência/Menus";
