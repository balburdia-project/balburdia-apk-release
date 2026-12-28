[English](README.md) | **Português (Brasil)**

# Balburdia para Android

Repositório oficial de divulgação e distribuição do aplicativo Android do **Balburdia** (`.apk`).

Este repositório é exclusivo para **publicação de versões (releases), instruções de instalação e atualizações automáticas do app**. Nenhum código-fonte é armazenado aqui.

- **Baixar Última Versão:** [github.com/balburdia-project/balburdia-apk-release/releases/latest](https://github.com/balburdia-project/balburdia-apk-release/releases/latest)
- **Package ID:** `br.com.tsnunes.balburdia`
- **Requisito Mínimo:** Android 8.0 (API 26) ou superior
- **Compatibilidade:** Servidor oficial do Balburdia (`https://balburdia.tsnunes.com.br`) e qualquer servidor self-hosted

---

## Aviso Importante de Instalação

> [!WARNING]
> **Avisos de segurança durante a instalação são normais.**
> Como o APK do Balburdia é distribuído diretamente pelo GitHub Releases e não pela Google Play Store, o Android, o navegador ou verificadores nativos (como **Google Play Protect**, Samsung, Xiaomi/HyperOS ou Motorola) podem exibir avisos como *"Este arquivo pode ser nocivo"*, *"App desconhecido"*, *"Desenvolvedor não reconhecido"* ou *"Instalar apps desconhecidos"*.
>
> Esse comportamento acontece automaticamente para qualquer aplicativo instalado fora da loja do Google e não indica problema no arquivo. Certifique-se sempre de baixar o `.apk` exclusivamente por este repositório oficial: [balburdia-project/balburdia-apk-release](https://github.com/balburdia-project/balburdia-apk-release/releases).

Para concluir a instalação quando o aviso aparecer:

1. Permita a opção **Instalar apps desconhecidos** para o seu navegador ou gerenciador de arquivos quando o Android solicitar.
2. Se o **Google Play Protect** exibir um alerta, toque em **Mais detalhes** e depois em **Instalar mesmo assim**.

---

## Principais Funcionalidades

- **Barra Superior Nativa Retrátil:** mantém a interface em tela cheia com uma abinha discreta centralizada no topo. Ao tocar nela, a barra superior expande oferecendo controles rápidos para trocar de servidor, alternar o áudio da chamada, recarregar, ativar o modo Keep-Alive, ajustar permissões e verificar atualizações.
- **Botão de Alto-falante e Fone (Speaker):** controle de 1 toque diretamente na barra superior retrátil para alternar entre **Alto-falante (Viva-voz)** e **Fone de chamadas** durante ligações e salas de voz. Respeita automaticamente fones Bluetooth ou com fio conectados e reproduz os sons de entrada/saída mesmo com o celular no modo silencioso ou vibrar.
- **Suporte a Vários Servidores (Multi-Servidor):** adicione, alterne e remova quantos servidores Balburdia desejar (`https://`, `http://` local/LAN ou apenas o domínio). **Qualquer servidor — incluindo o servidor oficial padrão — pode ser removido** com diálogo de confirmação. Sessões, cookies e dados ficam isolados por servidor e, quando não há nenhum servidor configurado, uma tela inicial permite adicionar um diretamente.
- **Notificações Ricas no Android (`MessagingStyle`):**
  - Mensagens agrupadas em estilo conversa (até 6 mensagens por DM, grupo ou canal), em vez de linhas soltas empilhadas.
  - Exibe foto de perfil circular do remetente, horário nativo, nome do servidor e contexto (DM / Grupo / `#canal`).
  - Canal dedicado de alta prioridade para chamadas recebidas com o toque próprio do Balburdia, vibração e cancelamento automático ao atender, recusar ou encerrar.
  - Ao tocar na notificação, o app abre diretamente a conversa ou o canal correspondente.
- **Privacidade em Visualização Única e Trava de Print:** proteção nativa `FLAG_SECURE` que bloqueia automaticamente capturas de tela (prints), gravação de tela e prévia nos apps recentes enquanto qualquer mensagem de visualização única (texto, foto, vídeo, áudio ou documento) estiver aberta, sendo desativada automaticamente ao fechar.
- **Câmera Nativa e Colagem de Imagens:** tire fotos direto pela barra do chat com prévia antes de enviar (permissão de câmera solicitada apenas ao usar) e cole imagens direto de teclados Android como Gboard, Samsung Keyboard e HyperOS.
- **Conexão em Segundo Plano (Keep-Alive) e Reconexão Rápida:**
  - Serviço em primeiro plano opcional (**Keep-Alive**) com preferência salva entre reinicializações, além de ativação automática durante chamadas de voz para manter a conexão com a tela bloqueada.
  - Atalhos integrados para permissão de notificações e uso de bateria **Sem restrições**.
  - Reconexão ágil ao retornar do segundo plano ou ao alternar entre Wi-Fi, dados móveis e VPN.
- **Teclado Suave e Tela Cheia:** filtro de variações de altura do teclado evita que barras de sugestão ou autopreenchimento fiquem deslocando o chat durante a digitação, e vídeos/transmissões em tela cheia contam com rotação automática e ocultação das barras do sistema.
- **Sincronização de Idioma ao Vivo:** acompanha automaticamente o idioma selecionado dentro do Balburdia (`pt-BR` ou `en-US`) nos menus nativos, diálogos e canais de notificação.
- **Atualizador Automático via GitHub Releases:** verifica este repositório ao abrir o app, acende o indicador de atualização na aba superior quando houver nova versão, baixa o `.apk` com barra de progresso e abre o instalador nativo do Android.

> [!NOTE]
> O compartilhamento de tela nativo no Android (`MediaProjection`) ainda não está disponível porque a WebView do Android não expõe `getDisplayMedia()`. O recurso está planejado para uma versão futura.

---

## Como Instalar e Usar

### 1. Baixar e Instalar
1. Acesse a página [Última Versão (Releases)](https://github.com/balburdia-project/balburdia-apk-release/releases/latest) pelo seu celular Android.
2. Em **Assets**, baixe o arquivo `.apk`.
3. Abra o arquivo baixado e autorize **Instalar apps desconhecidos** (e **Mais detalhes -> Instalar mesmo assim** caso o Play Protect exiba alerta).
4. Abra o **Balburdia** pela tela inicial.

### 2. Usando a Barra Superior Retrátil
- Ao abrir, o app funciona em tela cheia com uma pequena abinha discreta na parte superior central.
- Toque na abinha para abrir a barra superior nativa, onde você pode:
  - **Alternar ou gerenciar servidores** (adicionar servidores próprios/self-hosted ou remover servidores existentes, incluindo o oficial padrão).
  - **Alternar entre Alto-falante (Speaker) e Fone** durante chamadas de voz com 1 toque.
  - **Ativar ou desativar o Keep-Alive** para manter a conexão em segundo plano com a tela apagada.
  - **Acessar atalhos de notificações e bateria** rapidamente.
  - **Recarregar** o servidor atual ou **verificar atualizações do app**.
- Toque para recolher a barra de volta à abinha superior quando quiser aproveitar toda a tela.

### 3. Adicionando ou Removendo Servidores
1. Abra a barra superior e entre no seletor de **Servidores**.
2. Para adicionar um novo servidor, informe um nome e o endereço (por exemplo: `chat.seudominio.com`, `https://chat.seudominio.com` ou `http://192.168.0.10:8080`).
3. Para remover qualquer servidor salvo (incluindo o servidor oficial padrão), toque na opção de remover e confirme.

### 4. Configurações Recomendadas (Notificações e Chamadas)
Para garantir notificações confiáveis em segundo plano e chamadas sem interrupções no Android:
1. Permita as **Notificações** quando solicitado (ou pelo atalho dentro da barra superior).
2. Defina o uso de bateria do Balburdia como **Sem restrições** para impedir que o sistema encerre a conexão em segundo plano.

### 5. Atualizando o App
- Sempre que uma nova versão for publicada neste repositório, um indicador de atualização aparece na abinha superior.
- Abra a barra superior, toque em **Atualizações**, baixe o novo `.apk` e confirme a instalação. Mantenha sempre as atualizações vindas deste mesmo repositório para preservar seus servidores e sessões salvos.

---

## Links do Ecossistema

| Componente | Descrição | Link |
| :--- | :--- | :--- |
| **Balburdia Server** | Backend de sinalização, salas e mídia | Privado |
| **Balburdia HA** | Proxy de alta disponibilidade, failover, sincronização e atualizador Docker/Portainer | [balburdia-HA](https://github.com/balburdia-project/balburdia-HA) |
| **Balburdia Desktop** | Instaladores nativos para Windows e Linux | [balburdia-releases](https://github.com/balburdia-project/balburdia-releases) |
| **Balburdia Mobile** | Releases do APK Android e auto-updater | [balburdia-apk-release](https://github.com/balburdia-project/balburdia-apk-release) |
| **Plugins** | Plugins oficiais e catálogo do Marketplace | [balburdia-plugins](https://github.com/balburdia-project/balburdia-plugins) |
| **Documentação** | Guias, arquitetura e tutoriais de configuração | [balburdia-docs](https://github.com/balburdia-project/balburdia-docs) |
