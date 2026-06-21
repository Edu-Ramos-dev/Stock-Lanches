# 🍔 StockLanches — Sistema de Gestão de Estoque com Microsserviços

> \*\*Projeto acadêmico extensionista desenvolvido no curso de Bacharelado em Sistemas de Informação — Senac (4º semestre)\*\*  
---

## 📖 Sobre o Projeto

O **StockLanches** é um sistema real de controle de estoque desenvolvido para atender uma lanchonete de verdade. O projeto nasceu de uma necessidade concreta identificada na **Lanchonete da Michelle**, em Taboão da Serra/SP: a proprietária precisava de uma ferramenta acessível para gerenciar produtos, insumos, vendas e receber alertas automáticos quando o estoque estivesse acabando.

O sistema foi desenvolvido por mim durante o curso, colocando em prática conceitos fundamentais de **arquitetura de microsserviços**, **desenvolvimento de APIs REST**, **banco de dados relacional com ORM** e **comunicação entre serviços** — habilidades centrais na formação de um desenvolvedor back-end moderno.

\---

## 🏗️ Arquitetura — 4 Serviços Java

O sistema é composto por um monolito principal (que roda a aplicação web) e 3 microsserviços independentes que estendem suas capacidades:

|Serviço|Porta|Responsabilidade|
|-|-|-|
|**monolito**|`8080`|Aplicação web principal — Thymeleaf + JPA + MySQL|
|**ms-captcha**|`8091`|Geração e validação de captcha PNG para proteger o cadastro|
|**ms-mensageria**|`8092`|Disparo automático de alertas por e-mail quando o estoque está crítico|
|**ms-pdf**|`8093`|Geração de relatórios PDF do histórico de movimentações|

Cada microsserviço é **totalmente independente**: possui seu próprio `pom.xml`, classe `main`, `application.properties` e ciclo de build. Todos compartilham o mesmo banco MySQL (`stocklanches`), mas só o monolito possui entidades JPA — os microsserviços são stateless.

### Comunicação entre serviços

O monolito consome os microsserviços via chamadas **REST HTTP internas**, protegidas pelo header `X-Internal-Key`. Se um microsserviço ficar fora do ar, o sistema **degrada graciosamente** — o core da aplicação continua funcionando.

\---

## ✨ Funcionalidades

* **Autenticação segura** com captcha adaptativo (aparece após 3 tentativas falhas)
* **Gestão de Produtos** — cadastro, edição e exclusão com ficha técnica de ingredientes
* **Controle de Insumos (Estoque)** — entrada/saída, quantidade mínima configurável
* **Ponto de Venda (PDV)** — baixa automática no estoque ao registrar uma venda
* **Alertas de Estoque Crítico** — sino 🔔 em tempo real no painel + e-mail automático via SMTP
* **Histórico de Movimentações** — log de auditoria com todos os eventos
* **Exportação de PDF** — relatório completo do histórico gerado pelo ms-pdf
* **Painel de Estatísticas** — visão consolidada do estoque

\---

## 🛠️ Tecnologias Utilizadas

|Camada|Tecnologia|
|-|-|
|Linguagem|Java 17|
|Framework principal|Spring Boot 3.5|
|Persistência|Spring Data JPA / Hibernate|
|Banco de dados|MySQL 8|
|Interface web|Thymeleaf + CSS3 + JavaScript|
|Geração de PDF|OpenPDF (LibrePDF)|
|E-mail|Spring Mail (SMTP Gmail)|
|Build|Maven (Maven Wrapper incluso)|

\---

## 🚀 Como Subir o Projeto

### Pré-requisitos

Antes de começar, certifique-se de ter instalado:

|Ferramenta|Versão|Verificação|
|-|-|-|
|**Java (JDK)**|17.x|`java --version`|
|**MySQL**|8.x|`mysql --version`|
|**Eclipse IDE for Enterprise Java**|2024-06+|Help → About|

> ⚠️ \*\*Mac com encoding UTF-8:\*\* se o Eclipse reclamar de "unmappable character", vá em \*\*Preferences → General → Workspace → Text file encoding\*\* e selecione \*\*UTF-8\*\*.

\---

### 1️⃣ Criar o banco de dados

Abra o terminal e acesse o MySQL:

```bash
mysql -u root -p
```

Dentro do console MySQL, execute:

```sql
CREATE DATABASE stocklanches DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4\_unicode\_ci;
EXIT;
```

> O Hibernate cria todas as tabelas automaticamente na primeira execução (`ddl-auto=update`).

\---

### 2️⃣ Configurar a senha do MySQL

Abra o arquivo:

```
monolito/src/main/resources/application.properties
```

Localize a linha abaixo e substitua pela senha real do seu MySQL local:

```properties
spring.datasource.password=SUA-SENHA-AQUI
```

Exemplo:

```properties
spring.datasource.password=root1234
```

> 💡 \*\*Alternativa (recomendada para equipes):\*\* defina a variável de ambiente `DB\_PASSWORD` no Eclipse em \*\*Run Configurations → Environment\*\*, sem precisar editar o arquivo.

\---

### 3️⃣ Configurar a chave interna dos microsserviços

Os 3 microsserviços (captcha, mensageria, pdf) protegem suas rotas com o header `X-Internal-Key`. Defina a variável de ambiente `INTERNAL\_KEY` com o valor:

```
ranger-vermelho-internal-2026
```

No Eclipse: Run Configurations → Environment → Add → `INTERNAL\_KEY` = `ranger-vermelho-internal-2026`

Repita essa configuração para os 4 projetos (monolito, ms-captcha, ms-mensageria, ms-pdf).

\---

### 4️⃣ Importar os 4 projetos no Eclipse

1. Extraia o zip em uma pasta, por exemplo: `\~/projetos/stocklanches/`
2. No Eclipse: **File → Import → Maven → Existing Maven Projects**
3. Em **Root Directory**, aponte para a pasta extraída
4. Marque os **4 projetos**: `monolito`, `ms-captcha`, `ms-mensageria`, `ms-pdf`
5. Clique em **Finish**

O Eclipse vai baixar as dependências Maven — isso pode levar 1 a 3 minutos na primeira vez. Aguarde a barra de progresso finalizar antes de continuar.

\---

### 5️⃣ Configurar e-mail (opcional)

O `ms-mensageria` opera em 3 modos, configurados em:

```
ms-mensageria/src/main/resources/application.properties
```

|Valor de `mensageria.modo`|Comportamento|
|-|-|
|`console`|Apenas loga o alerta no terminal. **Funciona sem internet.** Ideal para apresentações.|
|`smtp`|Envia e-mail real via Gmail. Exige credenciais válidas.|
|`both` *(padrão)*|Loga no terminal e tenta enviar e-mail. Se o SMTP falhar, o console continua funcionando.|

**Para enviar e-mail de verdade**, defina as variáveis de ambiente:

```bash
# Linux/Mac
export SMTP\_USER=seu-email@gmail.com
export SMTP\_PASSWORD=xxxx-xxxx-xxxx-xxxx   # senha de app de 16 caracteres

# Windows (cmd)
set SMTP\_USER=seu-email@gmail.com
set SMTP\_PASSWORD=xxxx-xxxx-xxxx-xxxx
```

> A senha de app é gerada em: \*\*Conta Google → Segurança → Senhas de app\*\* (requer verificação em 2 etapas ativa). Use a senha de 16 caracteres, \*\*não\*\* a senha normal da conta.

**Para apresentações sem internet:** mude `mensageria.modo=console`. O alerta aparece no console do Eclipse sem depender de rede.

\---

### 6️⃣ Subir os serviços — ordem obrigatória

⚠️ **A ordem importa.** Aguarde cada serviço exibir a mensagem `Started ... in N seconds` no console antes de iniciar o próximo.

**Passo a passo:**

1. Confirme que o **MySQL está rodando**
2. **ms-captcha** → clique com botão direito em `MsCaptchaApplication.java` → **Run As → Java Application**
3. **ms-mensageria** → Run As → Java Application em `MsMensageriaApplication.java`
4. **ms-pdf** → Run As → Java Application em `MsPdfApplication.java`
5. **monolito** → Run As → Java Application em `DemoApplication.java`

Quando todos estiverem no ar:

```
http://localhost:8080  → monolito (aplicação principal)
http://localhost:8091  → ms-captcha
http://localhost:8092  → ms-mensageria
http://localhost:8093  → ms-pdf
```

> 💡 Para acompanhar os consoles dos 4 serviços simultaneamente no Eclipse, clique no ícone de monitores empilhados no canto superior direito do painel \*\*Console\*\* para alternar entre eles.

\---

### 7️⃣ Acessar o sistema

Abra o navegador em: **http://localhost:8080/login**

1. Clique em **Cadastro** — o ms-captcha já estará sendo consumido
2. Faça login com o usuário criado
3. Cadastre um produto e configure um **estoque mínimo**
4. Registre uma saída que baixe o estoque abaixo do mínimo → o ms-mensageria dispara o alerta (veja o console)
5. Vá em **Histórico** → clique em **Baixar Histórico em PDF** → o ms-pdf gera e entrega o arquivo

\---

## 🧪 Testando os microsserviços isoladamente

### ms-captcha — gerar um captcha

```
GET http://localhost:8091/api/captcha/novo
```

Deve retornar JSON com `id` e `imagemBase64`.

### ms-mensageria — disparar alerta manualmente

```bash
curl -X POST http://localhost:8092/api/email/alerta-estoque \\
  -H "Content-Type: application/json" \\
  -H "X-Internal-Key: ranger-vermelho-internal-2026" \\
  -d '{
    "produto": "X-Burger",
    "quantidadeAtual": 3,
    "quantidadeMinima": 10,
    "emailDestinatario": "teste@teste.com"
  }'
```

### ms-pdf — gerar PDF de teste

```bash
curl -X POST http://localhost:8093/api/pdf/historico \\
  -H "Content-Type: application/json" \\
  -H "X-Internal-Key: ranger-vermelho-internal-2026" \\
  -d '{
    "logs": \[
      {
        "dataHora": "10/06/2026 10:00",
        "tipo": "Saida",
        "nomeProduto": "X-Burger",
        "quantidade": 2,
        "usuarioResponsavel": "michelle"
      }
    ],
    "geradoPor": "michelle"
  }' \\
  --output teste.pdf
```

\---

## 🛠️ Solução de Problemas

**"Port 8080 already in use"**  
Outro processo está ocupando a porta. Encerre-o:

* Mac/Linux: `lsof -i :8080` → `kill -9 <pid>`
* Windows: `netstat -ano | findstr :8080` → `taskkill /PID <pid> /F`

**"Unmappable character for encoding US-ASCII" no Eclipse**  
Vá em **Preferences → General → Workspace → Text file encoding → Other → UTF-8**, salve e execute **Project → Clean**.

**Captcha não aparece no cadastro**  
O ms-captcha (porta 8091) não está rodando. O sistema continua funcionando sem ele — é uma degradação proposital.

**"Microsservico de PDF indisponivel"**  
O ms-pdf caiu ou não foi iniciado. Suba-o novamente (porta 8093).

**E-mail não chega**  
Verifique se `mensageria.modo` está como `smtp` ou `both`, e se a senha de app de 16 caracteres está correta. Veja o log do ms-mensageria no Eclipse — se aparecer `FALHA SMTP`, o problema é de credencial ou conectividade, mas o alerta já foi registrado no console.

**Senha de usuário não funciona após recriar o banco**  
Usuários precisam ser cadastrados novamente quando o banco é recriado do zero. Usuários já existentes têm a senha convertida automaticamente para BCrypt no primeiro login bem-sucedido.

\---

## 📁 Estrutura do Projeto

```
Stock-Lanches/
├── monolito/              → porta 8080 — aplicação web principal (Thymeleaf + JPA + MySQL)
│   ├── src/main/java/     → controllers, services, repositories, models, DTOs
│   ├── src/main/resources/
│   │   ├── templates/     → páginas HTML (Thymeleaf)
│   │   ├── static/        → CSS e JavaScript
│   │   └── application.properties
│   └── pom.xml
│
├── ms-captcha/            → porta 8091 — geração de captcha PNG distorcido
│   └── ...
│
├── ms-mensageria/         → porta 8092 — alertas de estoque baixo por e-mail
│   └── ...
│
├── ms-pdf/                → porta 8093 — geração de PDF do histórico
│   └── ...
│
└── README.md              → este arquivo
```

\---

## 🎓 Aprendizados e Habilidades Desenvolvidas

Este projeto foi um laboratório prático onde desenvolvi diversas competências técnicas:

* **Arquitetura de Microsserviços** — decomposição de funcionalidades em serviços independentes, comunicação via REST e degradação graciosa em caso de falha
* **Desenvolvimento de APIs REST** — criação de endpoints, tratamento de exceções com `@ControllerAdvice`, validação de payloads e autenticação via header customizado
* **Banco de Dados Relacional** — modelagem de entidades, relacionamentos JPA/Hibernate, queries com Spring Data e migrações automáticas de schema
* **Spring Boot na prática** — configuração de contexto, injeção de dependências, properties com variáveis de ambiente, DevTools e Maven Wrapper
* **Integração entre serviços** — consumo de APIs internas com `RestTemplate`, proteção de rotas internas e contrato de comunicação entre o monolito e os microsserviços
* **Funcionalidades avançadas** — geração de PDF com OpenPDF, envio de e-mail via SMTP, geração de captcha em memória com cache TTL e polling assíncrono no frontend

\---



