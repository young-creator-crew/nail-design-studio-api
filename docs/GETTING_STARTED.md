# Nail Design Studio API — Manual do Desenvolvedor

## 1. Introdução

Este documento orienta os desenvolvedores na configuração do ambiente local, instalação das ferramentas, preparação do banco de dados, compilação, execução e testes do backend do Nail Design Studio.

## 2. Pré-requisitos

Antes de iniciar, instale as seguintes ferramentas:

| Ferramenta | Versão de referência | Finalidade |
|---|---|---|
| Java JDK (Eclipse Temurin) | 21 | Desenvolvimento e execução do Java |
| Spring Boot | 4.2.0 | Framework backend |
| Maven | 3.10.2 | Gerenciamento de dependências e build |
| MySQL Server | 8.4 | Banco de dados relacional |
| Git | 2.x | Controle de versão |
| Visual Studio Code | Atualizada | Ambiente de desenvolvimento |

Links para instalação:

- Java JDK: https://adoptium.net/
- MySQL: https://dev.mysql.com/downloads/
- Git: https://git-scm.com/downloads
- VS Code: https://code.visualstudio.com/

Não é necessário instalar o Maven ou o Spring Boot separadamente. O projeto possui um Maven Wrapper, responsável por disponibilizar a versão definida no repositório e resolver as dependências da aplicação.

Este tutorial utiliza Windows e PowerShell como ambiente de referência.

## 3. Configuração do VS Code

Instale os seguintes pacotes de extensões:

- Extension Pack for Java — Microsoft.
- Spring Boot Extension Pack — VMware.

Esses pacotes disponibilizam recursos de desenvolvimento Java, depuração, gerenciamento Maven, execução de testes e integração com o Spring Boot.

Valide as instalações executando no terminal:

```powershell
java -version
javac -version
git --version
code --version
```

Certifique-se de que o Java utilizado corresponde ao JDK 21 e de que as variáveis JAVA_HOME e PATH estão corretamente configuradas.

## 4. Clonagem do repositório

Certifique-se de possuir acesso ao repositório no GitHub.

Execute:

```powershell
git clone https://github.com/young-creator-crew/nail-design-studio-api.git
cd nail-design-studio-api
code .
```

Aguarde o VS Code importar o projeto Maven e resolver suas dependências.

Na raiz do projeto, valide o Maven Wrapper:

```powershell
.\mvnw.cmd --version
```

Confirme que o Maven está utilizando o Java 21.

## 5. Configuração do banco de dados

### 5.1 — Inicialização do MySQL

Certifique-se de que o serviço MySQL está instalado e em execução.

No PowerShell:

```powershell
Get-Service *MySQL*
Test-NetConnection 127.0.0.1 -Port 3306
```

O resultado esperado da verificação de conexão é:

```text
TcpTestSucceeded : True
```

Caso o serviço esteja parado, inicialize-o pelo gerenciador de serviços do Windows. O nome do serviço pode variar conforme a instalação.

### 5.2 — Criação dos bancos

O projeto utiliza dois bancos de dados independentes:

| Banco | Finalidade |
|---|---|
| nail_design_studio_dev | Desenvolvimento local |
| nail_design_studio_test | Execução de testes automatizados |

Acesse o MySQL Workbench ou outro cliente SQL utilizando uma conta administrativa.

Em uma instalação nova, execute:

```sql
CREATE DATABASE nail_design_studio_dev
    CHARACTER SET utf8mb4;

CREATE DATABASE nail_design_studio_test
    CHARACTER SET utf8mb4;
```

Caso os bancos já existam, preserve-os e verifique suas configurações antes de realizar alterações.

A separação garante que os testes não interfiram nos dados utilizados durante o desenvolvimento.

### 5.3 — Criação dos usuários

Crie um usuário independente para cada ambiente.

```sql
CREATE USER 'nail_dev'@'127.0.0.1'
    IDENTIFIED BY RANDOM PASSWORD;

CREATE USER 'nail_test'@'127.0.0.1'
    IDENTIFIED BY RANDOM PASSWORD;
```

Guarde as senhas geradas em um local seguro.

Conceda permissões restritas aos respectivos bancos locais:

```sql
GRANT ALL PRIVILEGES
ON `nail\_design\_studio\_dev`.*
TO 'nail_dev'@'127.0.0.1';

GRANT ALL PRIVILEGES
ON `nail\_design\_studio\_test`.*
TO 'nail_test'@'127.0.0.1';
```

As barras invertidas fazem com que os underscores sejam interpretados literalmente nas concessões de privilégios.

Verifique as permissões:

```sql
SHOW GRANTS FOR 'nail_dev'@'127.0.0.1';

SHOW GRANTS FOR 'nail_test'@'127.0.0.1';
```

Cada usuário deverá acessar exclusivamente seu respectivo banco.

Nunca utilize o usuário root para executar a aplicação ou os testes.

## 6. Configuração das variáveis de ambiente

As credenciais do banco de dados não devem ser inseridas diretamente no código-fonte.

O Spring Boot utiliza as seguintes variáveis de ambiente:

| Variável | Finalidade |
|---|---|
| SPRING_DATASOURCE_URL | Endereço JDBC do banco |
| SPRING_DATASOURCE_USERNAME | Usuário do banco |
| SPRING_DATASOURCE_PASSWORD | Senha do usuário |

Opcionalmente, para armazenar configurações locais, crie dois arquivos na raiz do projeto.

**.env.dev**

```properties
SPRING_DATASOURCE_URL=jdbc:mysql://127.0.0.1:3306/nail_design_studio_dev
SPRING_DATASOURCE_USERNAME=nail_dev
SPRING_DATASOURCE_PASSWORD=SUA_SENHA_DEV
```

**.env.test**

```properties
SPRING_DATASOURCE_URL=jdbc:mysql://127.0.0.1:3306/nail_design_studio_test
SPRING_DATASOURCE_USERNAME=nail_test
SPRING_DATASOURCE_PASSWORD=SUA_SENHA_TEST
```

Substitua os valores de exemplo pelas suas credenciais locais.

Esses arquivos estão protegidos pelo .gitignore e não devem ser versionados.

**Importante:** o Spring Boot não carrega automaticamente esses arquivos .env. As variáveis precisam ser fornecidas ao processo pelo terminal ou pela configuração da IDE.

## 7. Compilação e execução dos testes

Abra um terminal PowerShell na raiz do projeto e configure as variáveis do banco de teste:

```powershell
$env:SPRING_DATASOURCE_URL = 'jdbc:mysql://127.0.0.1:3306/nail_design_studio_test'
$env:SPRING_DATASOURCE_USERNAME = 'nail_test'

$senha = Read-Host 'Senha do banco de teste' -AsSecureString

$env:SPRING_DATASOURCE_PASSWORD = [System.Net.NetworkCredential]::new('', $senha).Password

Remove-Variable senha
```

Execute:

```powershell
.\mvnw.cmd clean verify
```

Esse comando realiza a limpeza dos artefatos anteriores, resolução de dependências, compilação, execução dos testes e empacotamento da aplicação.

O resultado esperado é:

```text
BUILD SUCCESS
```

Na versão inicial do projeto, existe um teste chamado contextLoads(), responsável por verificar se o contexto da aplicação Spring consegue ser carregado corretamente.

Resultado da versão inicial:

```text
Tests run: 1
Failures: 0
Errors: 0
Skipped: 0
```

O arquivo JAR será gerado no diretório target/.

## 8. Executando a aplicação

Abra outro terminal PowerShell para evitar misturar as credenciais dos ambientes.

Configure as variáveis do banco de desenvolvimento:

```powershell
$env:SPRING_DATASOURCE_URL = 'jdbc:mysql://127.0.0.1:3306/nail_design_studio_dev'
$env:SPRING_DATASOURCE_USERNAME = 'nail_dev'

$senha = Read-Host 'Senha do banco de desenvolvimento' -AsSecureString

$env:SPRING_DATASOURCE_PASSWORD = [System.Net.NetworkCredential]::new('', $senha).Password

Remove-Variable senha
```

Execute:

```powershell
.\mvnw.cmd spring-boot:run
```

A aplicação estará disponível em:

http://localhost:8080

Em outro terminal, verifique a resposta HTTP:

```powershell
curl.exe -i http://localhost:8080
```

Na versão inicial do projeto, uma resposta HTTP 401 Unauthorized é esperada devido às configurações do Spring Security.

Verifique também se os logs confirmam a inicialização completa da aplicação e a conexão com o banco de dados.

Para encerrar a aplicação, pressione Ctrl + C.

Feche os terminais que receberam as credenciais quando terminar de utilizá-los.

## 9. Executando testes diretamente pelo VS Code

Para executar testes utilizando a interface gráfica do VS Code, crie ou edite o arquivo:

`.vscode/settings.json`

Adicione a seguinte configuração, preservando outras configurações existentes:

```json
{
    "java.test.config": [
        {
            "name": "MySQL local de teste",
            "envFile": "C:/CAMINHO/DO/PROJETO/.env.test"
        }
    ],
    "java.test.defaultConfig": "MySQL local de teste"
}
```

Substitua o caminho de exemplo pelo caminho absoluto do arquivo .env.test em sua máquina.

Abra a classe NailDesignStudioApiApplicationTests.java no diretório src/test/java e execute o teste contextLoads() através da opção Run Test ou pela aba Testing do VS Code.

O arquivo de configuração local do VS Code também está protegido pelo .gitignore.

## 10. Segurança e versionamento

Antes de realizar qualquer commit, verifique os arquivos modificados:

```powershell
git status
git diff
```

Confirme que os arquivos locais estão sendo ignorados:

```powershell
git check-ignore .env.dev .env.test .vscode/settings.json
```

O repositório está configurado para ignorar:

- Arquivos de credenciais e variáveis de ambiente.
- Configurações locais.
- Chaves privadas.
- Certificados e keystores.
- Logs e arquivos temporários.
- Artefatos de compilação.
- Configurações locais das IDEs.

Nunca versione senhas, tokens, credenciais ou dados reais de clientes.

O .gitignore não protege arquivos sensíveis que já tenham sido adicionados ao histórico Git. Sempre revise as alterações antes de realizar um commit.

## 11. Resolução de problemas comuns

| Problema | Possível solução |
|---|---|
| Java não reconhecido | Verificar JAVA_HOME e PATH. |
| Versão incorreta do Java | Configurar o JDK 21 no terminal e na IDE. |
| Failed to configure a DataSource | Verificar as variáveis de ambiente. |
| Access denied for user | Conferir usuário, senha e permissões MySQL. |
| Unknown database | Verificar se o banco correspondente foi criado. |
| Communications link failure | Verificar serviço, endereço e porta do MySQL. |
| Port 8080 already in use | Identificar o processo que está utilizando a porta. |
| Teste funciona no terminal, mas não na IDE | Verificar a configuração do Test Runner e o caminho do .env.test. |
| Maven Wrapper apresenta erro de cache | Verificar permissões do diretório de cache e executar em um terminal normal. |
| HTTP 401 Unauthorized | Comportamento esperado na versão inicial, devido ao Spring Security. |
| GitHub exige autenticação | Verificar as permissões e a autenticação da conta. |

Não remova dependências, desabilite testes ou desative mecanismos de segurança apenas para contornar erros de configuração.

## 12. Checklist de configuração

O ambiente estará preparado para desenvolvimento quando todos os requisitos abaixo forem atendidos:

- [ ] JDK 21 instalado e configurado.
- [ ] Git instalado e autenticado.
- [ ] VS Code configurado para Java e Spring Boot.
- [ ] Repositório clonado.
- [ ] Projeto Maven importado.
- [ ] Maven Wrapper funcional.
- [ ] MySQL instalado e em execução.
- [ ] Bancos de desenvolvimento e teste criados.
- [ ] Usuários e permissões configurados.
- [ ] Variáveis de ambiente configuradas.
- [ ] Compilação e empacotamento concluídos.
- [ ] Testes executados com sucesso.
- [ ] Aplicação inicializada corretamente.
- [ ] Testes reconhecidos e executados pelo VS Code.
- [ ] Credenciais e arquivos locais fora do versionamento.

Após concluir todos os requisitos, o desenvolvedor estará apto a contribuir com o projeto, respeitando as diretrizes de desenvolvimento estabelecidas pela equipe.

---

**Projeto:** Nail Design Studio API

**Referência:** Etapa 01 — Diagnóstico e configuração inicial.

**Versão do manual:** 1.0

**Última atualização:** 04/12/2026

**Commit de referência:** da6f701
