Projeto em Python desenvolvido para demonstrar o funcionamento da criptografia simétrica utilizando a biblioteca `cryptography` (especificamente a implementação Fernet). 
O projeto foi dividido em dois scripts independentes para simular um cenário real de envio e recebimento de dados protegidos.
O fluxo do sistema foi desenhado para separar a etapa de proteção dos dados da etapa de leitura:
Gera uma chave simétrica segura e aleatória.
   - Solicita uma mensagem de texto do usuário.
   - Criptografa o texto e salva o resultado em dois arquivos locais: `chave.key` (a chave de acesso) e `mensagem.txt` (o conteúdo protegido).
Lê os arquivos `chave.key` e `mensagem.txt` gerados anteriormente.
   - Utiliza a chave recuperada para abrir o conteúdo.
   - Exibe a mensagem original decodificada na tela.

necessário ter a biblioteca cryptography. acessar o prompt de comando e digitar pip install cryptography, para então instalar a mesma.
as bibliotecas python criptografar.py, python descriptografar.py também são interessantes, para criptografar, e posteriormente, descriptografar arquivos.
