# Simulação de Ataques Brute Force com Medusa e Kali Linux

## 1. Contexto do projeto

Este projeto foi desenvolvido como parte do bootcamp **Santander - Cibersegurança do Zero à Prática**, oferecido pela DIO (Digital Innovation One).

A atividade teve como objetivo aplicar conhecimentos introdutórios de cibersegurança por meio da simulação de tentativas de autenticação em um ambiente de laboratório controlado, utilizando a ferramenta Medusa e diferentes serviços de rede.

Durante os exercícios, foram exploradas três situações:

- **FTP:** simulação de força bruta para identificação de credenciais de acesso.
- **DVWA:** simulação de força bruta em um formulário de autenticação web.
- **SMB:** enumeração de usuários e simulação de password spraying em um serviço de compartilhamento de arquivos.

O laboratório foi desenvolvido com máquinas virtuais, permitindo observar o funcionamento das ferramentas, analisar respostas dos serviços e validar os resultados obtidos.

## Sobre este projeto

Este é meu primeiro projeto prático na área de cibersegurança e representa o início da minha jornada de aprendizado nesse campo.

Mais do que executar ferramentas e comandos, a proposta foi compreender cada etapa do processo, observar os resultados, identificar dificuldades e desenvolver uma visão prática sobre vulnerabilidades relacionadas à autenticação.

A documentação reúne os procedimentos realizados, os resultados obtidos e as evidências de cada exercício.

## 2. Preparação do ambiente

Para a realização dos exercícios, foi necessário preparar um ambiente virtual de testes utilizando o Oracle VM VirtualBox.

Inicialmente, foram realizados os downloads das imagens do Kali Linux e do Metasploitable 2. Em seguida, as duas máquinas virtuais foram criadas e configuradas no VirtualBox.

Para permitir a comunicação entre elas, foi utilizado o modo de rede **Host-Only Adapter**, criando uma rede privada para a realização das atividades práticas.

Após a configuração, foi identificado o endereço IP da máquina Metasploitable 2 por meio do comando `ip a`.

![Preparação do ambiente](imagens/01-ip.png)

No Kali Linux, a conectividade com a máquina de destino foi verificada utilizando o comando `ping`. Em seguida, foi realizada uma análise de portas e serviços com a ferramenta Nmap, utilizando o seguinte comando:

```bash
nmap -sV -p 21,22,80,139,445 192.168.56.101
```

![Nmap](imagens/02-nmap.png)

A análise permitiu identificar os serviços disponíveis nas portas selecionadas, que foram utilizados como referência para os exercícios seguintes.


### 3. Exercício 1: Simulação de força bruta em FTP

**Objetivo:** simular tentativas automatizadas de autenticação no serviço FTP do Metasploitable 2, utilizando combinações de usuários e senhas armazenadas em wordlists.

**3.1 — Identificação do serviço**

Após a análise realizada com Nmap, foi identificada a disponibilidade do serviço FTP na máquina de destino.

Foi realizada uma primeira tentativa de conexão utilizando:

```bash
ftp 192.168.56.101
```

Após uma tentativa de autenticação sem sucesso, foram preparadas listas de possíveis usuários e senhas para a realização dos testes.

**3.2 — Criação das wordlists**

Lista de usuários:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

Lista de senhas:

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```
![Criando Wordlists](imagens/03-criando-wordlists.png)

**3.3 — Execução com Medusa**

Com as listas preparadas, foi utilizada a ferramenta Medusa para realizar as tentativas automatizadas de autenticação:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```
![Ataque Medusa](imagens/04-ataque-medusa.png)

O comando utilizou o módulo FTP, as duas wordlists criadas e seis tarefas simultâneas.

**3.4 — Resultado e validação**

Durante a execução, a ferramenta identificou uma combinação de usuário e senha que retornou o status `SUCCESS`.

Para validar o resultado, foi realizada uma nova conexão ao serviço FTP, utilizando as credenciais identificadas pelo Medusa.

A autenticação foi concluída com sucesso, confirmando que a combinação encontrada permitia acesso ao serviço.

![Login Successful](imagens/05-login-successfull.png)

**Conclusão do exercício:** a atividade demonstrou os riscos associados ao uso de credenciais fracas e à ausência de mecanismos adequados de proteção contra tentativas automatizadas de autenticação.


### 4. Exercício 2: Simulação de força bruta em formulário web

**Objetivo:** realizar uma simulação de tentativas automatizadas de autenticação em um formulário web, utilizando o DVWA (Damn Vulnerable Web Application).

**4.1 — Acesso e análise do formulário**

Inicialmente, foi acessada a aplicação DVWA pelo navegador, utilizando o endereço IP da máquina Metasploitable 2.

Foi realizada uma tentativa de login com credenciais aleatórias, que resultou em uma mensagem de erro.

![Network](imagens/06-network-formulario.png)

Em seguida, foram abertas as Ferramentas do Desenvolvedor do navegador, acessadas pela opção *Inspecionar*, e selecionada a aba **Network**.

Nessa etapa, foram analisadas as requisições realizadas pelo formulário, identificando os campos enviados e a mensagem retornada pela aplicação quando a autenticação não era bem-sucedida.

**4.2 — Criação das wordlists**

Foram criadas duas novas listas, uma contendo possíveis nomes de usuários e outra contendo possíveis senhas, seguindo o mesmo procedimento utilizado no exercício anterior.

![Criando Wordlists](imagens/07-criacao-wordlists.png)

**4.3 — Execução com Medusa**

Foi utilizado o módulo HTTP da ferramenta Medusa para realizar as tentativas de autenticação no formulário.

Comando utilizado:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```


**4.4 — Análise dos resultados e validação**

Durante a execução, foram identificados resultados `SUCCESS` que não correspondiam a autenticações realmente válidas, caracterizando falsos positivos. Diante disso, consultei o DIO Agent para investigar o comportamento apresentado e testar uma variação do comando. Também consultei as opções de ajuda da Medusa, utilizando os parâmetros -M e -q para verificar informações sobre o módulo HTTP e sua utilização.

Apesar dessa inconsistência, foi possível identificar uma combinação válida entre os resultados apresentados.

![Resultado](imagens/08-resultado-formulario.png)

Para confirmar a descoberta, foi realizado um novo login manual no DVWA utilizando as credenciais identificadas pela ferramenta. O acesso foi bem-sucedido.

![DVWA](imagens/09-validacao-dvwa.png)

**Conclusão do exercício:** a atividade permitiu compreender como formulários web processam requisições de autenticação e como a interpretação incorreta das respostas da aplicação pode gerar falsos positivos durante testes automatizados. Também demonstrou a importância de validar os resultados obtidos pelas ferramentas.


### 5. Exercício 3: Enumeração SMB e Password Spraying

**Objetivo:** simular um cenário corporativo com configurações inadequadas de segurança, realizando enumeração de usuários e testes de autenticação no serviço SMB.

**5.1 — Enumeração com Enum4linux**

Inicialmente, foi utilizada a ferramenta Enum4linux para obter informações sobre o serviço SMB da máquina de destino:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

![Enumeração](imagens/10-enumeracao-smb.png)

O resultado foi exibido no terminal e armazenado no arquivo `enum4_output.txt`.

Para consultar o conteúdo do arquivo, foi utilizado:

```bash
less enum4_output.txt
```

A enumeração permitiu identificar informações do serviço e uma lista de usuários disponíveis no ambiente.

**5.2 — Criação das wordlists**

Com base nas informações levantadas, foram preparadas as listas utilizadas nos testes.

Lista de usuários:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
```

Lista de senhas:

```bash
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

![Wordlists](imagens/11-criacao-wordlists.png)

**5.3 — Execução com Medusa**

Foi utilizado o módulo SMBNT da ferramenta Medusa para realizar os testes de autenticação:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

![Medusa Password Spraying](imagens/12-medusa-password-spraying.png)

A execução utilizou as listas preparadas, o módulo SMBNT e os parâmetros de tarefas simultâneas definidos no comando.

**5.4 — Validação com smbclient**

Após a identificação de uma combinação válida pelo Medusa, foi utilizado o cliente SMB para verificar a autenticação e consultar os compartilhamentos disponíveis:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

Ao solicitar a senha, foram inseridas as credenciais identificadas durante a execução do Medusa.

A autenticação foi bem-sucedida, confirmando a validade da combinação encontrada.

![Validação smbclient](imagens/13-validacao-acesso-smbclient.png)

**Conclusão do exercício:** a atividade demonstrou como a enumeração de usuários, combinada com credenciais vulneráveis, pode facilitar tentativas de acesso não autorizado a serviços SMB.


## 6. Medidas de segurança e mitigação

As atividades realizadas demonstraram alguns riscos relacionados à autenticação e à exposição de serviços de rede. Entre as principais medidas que podem ajudar a prevenir esses problemas, destacam-se:

- **Políticas de senhas:** utilizar senhas fortes, únicas e difíceis de adivinhar, evitando combinações comuns ou previsíveis.
- **Proteção contra tentativas automatizadas:** implementar limites de tentativas de autenticação, mecanismos de bloqueio temporário e monitoramento de acessos suspeitos.
- **Autenticação multifator (MFA):** adicionar uma camada extra de proteção aos processos de autenticação.
- **Monitoramento e auditoria:** registrar e analisar tentativas de login, falhas de autenticação e atividades incomuns.
- **Controle de acesso SMB:** restringir o acesso aos compartilhamentos de rede, aplicando permissões de acordo com a necessidade de cada usuário.
- **Proteção de serviços:** desabilitar serviços desnecessários e utilizar protocolos seguros para transmissão de informações e credenciais.


## 7. Uso ético e responsável

Este projeto foi desenvolvido exclusivamente para fins educacionais, em um ambiente de laboratório controlado, utilizando máquinas virtuais configuradas para atividades práticas de aprendizado.

As técnicas e ferramentas apresentadas devem ser utilizadas somente em ambientes próprios ou mediante autorização expressa dos responsáveis.

O objetivo deste projeto é promover o aprendizado sobre vulnerabilidades, autenticação e práticas de segurança, contribuindo para a formação de uma postura consciente e responsável na área de cibersegurança.
