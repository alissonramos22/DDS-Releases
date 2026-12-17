# DDS (Dynamic Display System) - Downloads Oficiais

Bem-vindo ao repositório de distribuição oficial do ecossistema **DDS (Dynamic Display System)**, plataforma de sinalização digital com foco industrial: indicadores, filas, mensagens e alertas Andon.

Todos os instaladores estão na aba **[Releases](../../releases)** deste repositório.

| Produto | Versão | Arquivo |
|---|---|---|
| DDS Server (DDS Core) | **1.5.1** | `DDS_Setup_1.5.1.exe` |
| DDS Client Instance Manager | 1.4.5 | `DDSClientManagerSetup_v1.4.5.exe` |
| DDS Android (player) | **1.0.1** | `dds_app.apk` |

---

## 📦 1. DDS Server (DDS Core - v1.5.1)
*Arquivo: `DDS_Setup_1.5.1.exe`*

O **DDS Server** é o núcleo do sistema, instalado no servidor local ou no computador principal da rede. Ele instala três serviços do Windows:

*   **Backend & API:** API REST FastAPI compilada em binário nativo (Cython), banco local SQLite com migrações automáticas e WebSocket de baixa latência.
*   **Web Admin:** painel para gerenciar telas, grupos, conteúdos, sequências, mensagens, alertas, conexões de dados e licença.
*   **Web Display:** player Server-Driven UI que roda no navegador da TV, com cache local e voz neural para chamadas e alertas.

**Ideal para:** servidor central de Digital Signage, painéis Andon e dashboards de produção (referência: 50+ telas por servidor em rede local).

---

## 🖥️ 2. DDS Client Instance Manager (v1.4.5)
*Arquivo: `DDSClientManagerSetup_v1.4.5.exe`*

Aplicativo Windows para os computadores ligados às TVs:
*   Abre o Display em tela cheia, uma instância por monitor (multi-monitor e video wall).
*   Funciona sem ninguém por perto: reinicia sozinho as instâncias que caírem.
*   Controle remoto pelo celular e controle de TVs LG e Samsung.

---

## 📱 3. DDS Android (v1.0.1)
*Arquivo: `dds_app.apk`*

Player para TVs e TV boxes Android (Android 5.0 ou superior): tela cheia, sempre ligada e iniciando junto com o aparelho. Instale o APK, informe o endereço do servidor e pareie a tela pelo painel Admin.

Link direto: `https://github.com/alissonramos22/DDS-Releases/releases/download/main/dds_app.apk`

> ⚠️ **Atualizando da 1.0.0 para a 1.0.1:** o app passou a ter assinatura própria do DDS, então o Android não instala por cima. Em cada TV, **desinstale** o DDS Display e instale o `dds_app.apk` novo (só desta vez). Informe de novo o endereço do servidor; a TV mostra um código de pareamento novo. Com o código na tela, abra no Admin o menu `⋯` da tela antiga (offline) > **Reparear** e escolha o código: ela volta com o mesmo nome, grupo e conteúdo. Não use "+ Adicionar tela".
>
> A 1.0.1 também corrige o player que não abria sem o servidor no ar depois de fechado e aberto de novo.

---

## 📥 Como Instalar

1. Acesse a aba **[Releases](../../releases)** e baixe `DDS_Setup_1.5.1.exe`.
2. Execute o instalador como Administrador.
3. Na página **Administrador**, crie o usuário e a senha do painel (mínimo 8 caracteres). **Não existe senha padrão:** guarde esses dados.
4. Abra o painel Admin no navegador: `http://localhost:5174` (ou `http://IP-DO-SERVIDOR:5174` em outro computador).
5. Em **Telas**, clique em **"+ Adicionar tela"** e siga as instruções para parear cada TV.

Portas padrão da instalação:

| Serviço | Porta |
|---|---|
| Admin | 5174 |
| Display (TVs) | 5173 |
| Backend / API | 8000 |

> **Nota:** se o Windows SmartScreen exibir o aviso de "aplicativo não reconhecido", clique em **"Mais informações"** e depois em **"Executar assim mesmo"**.

---

## 🔄 Como Atualizar

Execute o instalador novo sobre a instalação existente. Dados, portas, usuários e telas pareadas são mantidos.

> ⚠️ **Atualizando de uma versão anterior à 1.5.0?**
> * **Licença:** as licenças emitidas antes da 1.5.0 deixam de valer. Peça uma licença nova **antes** de atualizar; sem ela, o servidor entra no plano FREE e, acima do limite de telas, as atualizações de dados pausam.
> * **Login:** os usuários do Admin precisam entrar de novo uma vez. Tokens de API e telas pareadas não mudam.
> * **Senha:** a atualização não troca senhas. Se você ainda usa `admin123`, troque a senha.

Esqueceu a senha do administrador? Abra um prompt como Administrador na pasta `bin` da instalação e rode `dds.exe create-admin --username <usuário>`.
