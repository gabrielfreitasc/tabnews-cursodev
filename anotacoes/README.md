## NODEJS

NVM (Node Version Manager)

- ```bash
  nvm ls #(listagem das versão do node)
  ```
- ```bash
  nvm install
  ```

  - lts/hydrogen -> A equipe de desenvolvimento promete mais tempo de suporte e compatibilidade entre uma subversão e outra

- ```bash
  nvm alias default
  ```

  - Vai definir a versão padrão do nodejs

- Arquivo _.nvmrc_ (serve para que outros desenvolvedores terem acesso a instruções de incialização)

---

### PACKAGE.JSON

O _package.json_ é um arquivo essencial em projetos JavaScript e Node.js que funciona como a "identidade" e "manual de instruções" do projeto, contendo metadados (nome, versão, descrição), gerenciando dependências (bibliotecas externas) e definindo scripts para automatizar tarefas

- ```
  npm init
  ```

##### Versionamento semântico

---

### PROTOCOLOS

| SIGLA | NOME                          | FUNÇÃO                                                        |     |
| ----- | ----------------------------- | ------------------------------------------------------------- | --- |
| HTTP  | HYPERTEXT TRANSFER PROTOCOL   | Protocolo que define regras para documentos                   |     |
| FTP   | FILE TRANSFER PROTOCOL        | Tranferência de arquivos                                      |     |
| SMTP  | SIMPLE MAIL TRANSFER PROTOCOL | Transferência de mensagens de e-mail                          |     |
| UDP   | USER DATAGRAM PROTOCOL        | Um pedaço de informação autocontido, por meio de interpolação |     |
| ...   | ...                           | ...                                                           |     |

- Um protocolo pode ser montado por cima do outro
- Vídeo do UDP vs TCP: [https://youtu.be/ZEEBsq3eQmg](https://youtu.be/ZEEBsq3eQmg)
