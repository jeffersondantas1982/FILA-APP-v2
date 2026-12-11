# FILA-APP v2.0 🏥

![Licença MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-blue.svg)
![Node.js](https://img.shields.io/badge/Node.js-16%2B-339933.svg)
![MySQL](https://img.shields.io/badge/MySQL-5.7%2B%20%7C%208.0%2B-4479A1.svg)
![SUS](https://img.shields.io/badge/Foco-Unidades%20do%20SUS-009739.svg)
<!-- Após vincular a release v2.0 ao Zenodo, substitua XXXXXXX pelo número do seu DOI e descomente a linha abaixo:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
-->

O **FILA-APP** é um sistema web **gratuito e de código aberto** para gerenciamento de filas de atendimento em tempo real, desenvolvido para **hospitais, ambulatórios, policlínicas, UBSs, UPAs e serviços especializados (SAE/CTA) do Sistema Único de Saúde (SUS)**.

Projetado para rodar **100% em rede local**, sem custos de licenciamento ou mensalidades em nuvem, o sistema organiza o fluxo de pacientes, diferencia atendimentos normais e prioritários, oferece chamada visual e sonora (TTS) e entrega indicadores gerenciais em tempo real — com controle granular de privacidade por setor para conformidade com a **LGPD (Lei nº 13.709/2018)**.

---

## 🚀 Principais Funcionalidades e Módulos

| Módulo | Rota de Acesso | Finalidade |
| :--- | :--- | :--- |
| **Instalador Web** | `/install.html` | Assistente gráfico de primeira configuração (banco de dados, tabelas e perfis). |
| **Login** | `/login.html` | Autenticação segura (JWT + Bcrypt) com controle de acesso por perfil (RBAC). |
| **Recepção** | `/index.html` | Emissão assistida de senhas (com coleta opcional do nome do paciente por setor) e reimpressão. |
| **Totem de Autoatendimento** | `/totem.html` | Emissão de senhas **Normal** e **Prioritária** em tela cheia (compatível com impressão térmica direta). |
| **Painel do Operador** | `/operator.html` | Chamada de próxima senha (priorizando filas prioritárias), rechamada, início, conclusão, ausência e redirecionamento entre setores. |
| **Painel TV (Público)** | `/panel.html` | Exibição em tempo real (Socket.IO) da senha chamada, sala/setor, atendimentos em curso, histórico recente, alerta sonoro e chamada por voz em português (TTS). |
| **Dashboard Gerencial** | `/dashboard.html` | KPIs em tempo real, tempos médios de espera/atendimento, picos de demanda e produtividade. |
| **Relatórios** | `/reports.html` | Consulta filtrada por período, setor, status e tipo, com exportação em CSV (Excel). |
| **Configurações** | `/settings.html` | Nome da instituição, impressão automática, gestão de setores (incluindo privacidade LGPD) e reset diário automático às 06:00. |

---

## 🔒 Conformidade com a LGPD — Modo de Ocultação de Nome por Setor

Em unidades do SUS que atendem demandas sensíveis (como **SAE/CTA, Infectologia, Saúde Mental, Serviço Social, Farmácia Especializada ou Ginecologia/Obstetrícia**), a exibição ou vocalização pública do nome do paciente em sala de espera pode violar a privacidade e o sigilo assistencial previstos na **LGPD (art. 5º, II — dados pessoais sensíveis referentes à saúde)**.

O **FILA-APP v2.0** adota o princípio de **privacidade por padrão (*Privacy by Default*)**:

- **Por padrão, todos os setores iniciam com a coleta/exibição de nome DESATIVADA (`Não`).**
- A configuração é **independente por setor**, permitindo combinar setores com chamada anônima (apenas senha) e setores com chamada nominal na mesma unidade.

### Como ativar ou verificar o modo de ocultação de nome por setor

1. Acesse o sistema com perfil **`SUPER_ADMIN`** ou **`GERENTE`** e abra **Configurações** (`/settings.html`).
2. Na seção **Gerenciar Setores**, localize a coluna **`Nome do Paciente`**:
   - **`Não` (Modo Ocultação LGPD — recomendado para setores sensíveis):**
     - Na **Recepção** (`/index.html`), o campo *Nome do Paciente* fica oculto e nenhum nome é armazenado no banco (`patient_name = NULL`).
     - No **Painel TV** (`/panel.html`), tanto o visor quanto a **chamada por voz (TTS)** anunciam **exclusivamente o código da senha, o setor e a sala** (ex.: *"Senha F01, Farmácia SAE, sala SAE"*).
   - **`Sim` (Modo Nominal — opcional para setores de atendimento geral):**
     - A Recepção passa a exibir o campo *Nome do Paciente* ao emitir a senha, e o nome é exibido no Painel do Operador e no Painel TV.
3. Você pode alternar entre **`Não`** e **`Sim`** com um clique direto na tabela de setores ou ao clicar em **Editar Setor** (caixa de seleção *"Coletar Nome do Paciente"*).

> [!TIP]
> **Boas práticas adicionais de LGPD na unidade:**
> - O **Totem de Autoatendimento** (`/totem.html`) nunca solicita nome do paciente, emitindo apenas senhas alfanuméricas.
> - Mantenha o banco de dados **estritamente na rede local** da unidade de saúde, com acesso restrito ao servidor e backup periódico.
> - Caso o banco já tenha sido criado em versão anterior (v1.x), execute `APLICAR_MIGRACAO.bat` (ou o script `migration_patient_name.sql`) para habilitar a coluna de controle por setor. Na v2.0, o servidor também verifica e cria essa coluna automaticamente na inicialização.

---

## 💻 Requisitos Mínimos de Hardware, Software e Rede

### 1. Servidor Local (onde o FILA-APP será executado)
| Item | Mínimo | Recomendado |
| :--- | :--- | :--- |
| **Processador** | Dual-Core 2.0 GHz | Quad-Core (Intel i3/i5 ou equivalente) |
| **Memória RAM** | 2 GB | 4 GB ou superior |
| **Armazenamento** | 500 MB livres | 2 GB livres (SSD para melhor resposta do MySQL) |
| **Sistema Operacional** | Windows 10/11 ou Linux (Ubuntu/Debian) | Windows 10/11 Pro ou Ubuntu Server 22.04+ LTS |
| **Software Base** | Node.js v16+ e MySQL 5.7+ (ou MariaDB) | Node.js v18/v20 LTS e MySQL 8.0+ |

### 2. Estações Clientes (sem instalação local)
- **Recepção e Consultórios (Operadores):** Qualquer computador ou notebook com navegador atualizado (Chrome, Edge ou Firefox).
- **Painel TV (Sala de Espera):** Smart TV com navegador ou computador/mini-PC/TV Box conectado via HDMI à TV, com saída de áudio habilitada para o alerta sonoro e síntese de voz (TTS).
- **Totem de Autoatendimento (Opcional):** Tablet, notebook ou monitor *touchscreen*. Suporta impressora térmica não fiscal (58 mm ou 80 mm) em modo silencioso via `START_TOTEM_SILENCIOSO.bat`.

### 3. Requisitos de Rede
- **Rede Local (LAN/Wi-Fi interna):** Todos os dispositivos (servidor, guichês, consultórios, totem e TV) devem estar na mesma rede local da unidade.
- **IP Fixo no Servidor:** Configure um IP interno estático (ou reserva DHCP no roteador, ex.: `192.168.1.50`) para que os atalhos das estações não mudem após reinicializações.
- **Porta TCP `3000`:** Libere a porta `3000` (ou a porta definida em `PORT` no arquivo `.env`) no Firewall do servidor para conexões da rede local (HTTP + WebSockets/Socket.IO).
- **Acesso à Internet:** O núcleo do sistema (API, banco MySQL e Socket.IO) opera **totalmente em rede local**. Caso a unidade opere em rede completamente isolada (sem internet), o sistema continua funcional, mas recomenda-se hospedar localmente ícones/fontes (FontAwesome/Inter) e o arquivo de áudio de alerta do `public/panel.html`.

---

## 📦 Instalação Local (Passo a Passo Enxuto)

### Pré-requisitos
1. Instale o **Node.js (v16+)** e o **MySQL Server (v5.7+ ou v8.0+)** no computador que atuará como servidor.
2. Baixe ou clone este repositório:
   ```bash
   git clone https://github.com/jeffersondantas1982/FILA-APP-v2.git
   cd FILA-APP-v2
   ```

### Opção 1: Instalação Guiada via Navegador (Recomendada)

1. **Instale as dependências** (no terminal ou dando duplo clique em `1-INSTALAR.bat` no Windows):
   ```bash
   npm install
   ```
2. **Inicie o servidor** (no terminal ou via `3-START.bat` no Windows):
   ```bash
   npm start
   ```
3. **Conclua pelo Assistente Web:**
   - Abra `http://localhost:3000` no navegador.
   - Na primeira execução (sem arquivo `.env`), o sistema redireciona automaticamente para `/install.html`.
   - Informe **Host** (`localhost`), **Usuário** (`root`), **Senha do MySQL** e **Nome do Banco** (`fila_app`).
   - Clique em **Validar e Iniciar**. O assistente criará o banco, as tabelas, os usuários padrão e o arquivo `.env` automaticamente.

### Opção 2: Configuração Manual (Equipes de TI / Linux)

1. Instale as dependências:
   ```bash
   npm install
   ```
2. Crie o banco e importe a estrutura SQL:
   ```bash
   mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS fila_app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
   mysql -u root -p fila_app < docs/database.sql
   mysql -u root -p fila_app < migration_patient_name.sql
   ```
3. Crie o arquivo `.env` na raiz a partir do `.env.example` (verificando o nome da variável `DB_PASS`):
   ```env
   DB_HOST=localhost
   DB_USER=root
   DB_PASS=sua_senha_mysql
   DB_NAME=fila_app
   DB_CONNECTION_LIMIT=10
   PORT=3000
   NODE_ENV=production
   JWT_SECRET=substitua_por_uma_chave_secreta_forte_de_32_caracteres
   ```
4. Inicie o servidor:
   ```bash
   npm start
   ```

### Acesso Inicial e Rede Local

Após concluir a instalação via Assistente Web, os seguintes perfis iniciais são criados (senha inicial padrão: **`123456`**):

| Usuário | Perfil | Função |
| :--- | :--- | :--- |
| `admin` | `SUPER_ADMIN` | Controle total (usuários, setores, configurações e relatórios) |
| `gerente` | `GERENTE` | Gestão de setores, configurações, dashboard e relatórios |
| `operador` | `OPERADOR` | Chamada e atendimento de senhas no consultório/guichê |
| `recepcao` | `RECEPCIONISTA` | Emissão manual de senhas na recepção |
| `porteiro` | `PORTEIRO` | Apoio na triagem/emissão de senhas |

> [!IMPORTANT]
> **Segurança:** Faça login com `admin` imediatamente após a implantação, altere as senhas de todos os perfis em **Gerenciar Usuários** (`/users.html`) e remova os perfis que não forem utilizados pela sua unidade.

Para acessar a partir de outros computadores, tablets ou da TV da unidade, substitua `localhost` pelo IP do servidor na rede local:
- **Painel TV:** `http://<IP-DO-SERVIDOR>:3000/panel.html`
- **Totem:** `http://<IP-DO-SERVIDOR>:3000/totem.html`
- **Operadores / Recepção / Gestão:** `http://<IP-DO-SERVIDOR>:3000/login.html`

> [!NOTE]
> Para guias operacionais detalhados, consulte também a documentação complementar em [`docs/MANUAL_INSTALACAO.md`](docs/MANUAL_INSTALACAO.md) e [`docs/MANUAL_COMPLETO_SISTEMA.md`](docs/MANUAL_COMPLETO_SISTEMA.md).

---

## 📚 Como Citar este Software

Se você utilizar o **FILA-APP** em sua unidade de saúde, projeto de extensão, TCC, dissertação ou artigo científico, utilize a referência abaixo (também disponível no botão **"Cite this repository"** do GitHub via [`CITATION.cff`](CITATION.cff)):

### Padrão ABNT (NBR 6023:2018)
> DANTAS, Jefferson Carvalho. **FILA-APP**: Sistema Aberto de Gerenciamento de Filas de Atendimento para Unidades de Saúde (SUS). Versão 2.0. São Luís: Universidade Federal do Maranhão (UFMA); Zenodo, 2026. Software. Disponível em: https://github.com/jeffersondantas1982/FILA-APP-v2. DOI: `https://doi.org/10.5281/zenodo.XXXXXXX` *(substituir após emissão do DOI no Zenodo)*.

### BibTeX
```bibtex
@software{dantas_2026_fila_app,
  author       = {Dantas, Jefferson Carvalho},
  title        = {{FILA-APP: Sistema Aberto de Gerenciamento de Filas de Atendimento para Unidades de Saúde (SUS)}},
  version      = {2.0.0},
  year         = {2026},
  publisher    = {Zenodo},
  url          = {https://github.com/jeffersondantas1982/FILA-APP-v2},
  doi          = {10.5281/zenodo.XXXXXXX}
}
```

---

## 🎓 Contexto Acadêmico e Autoria

Este projeto foi desenvolvido como requisito obrigatório apresentado à **Universidade Federal do Maranhão (UFMA)** para obtenção do título de **Especialista em Saúde Digital no SUS**.

- **Autor**: Jefferson Carvalho Dantas — ORCID: [0000-0002-1446-3896](https://orcid.org/0000-0002-1446-3896)
- **Instituição**: Universidade Federal do Maranhão (UFMA) — Especialização em Saúde Digital no SUS
- **Repositório Oficial**: [github.com/jeffersondantas1982/FILA-APP-v2](https://github.com/jeffersondantas1982/FILA-APP-v2)

Contribuições de equipes de TI de Secretarias de Saúde, hospitais, universidades e comunidade são bem-vindas! Consulte o arquivo [CONTRIBUTING.md](CONTRIBUTING.md) para detalhes sobre como reportar melhorias e enviar *pull requests*.

---

## ⚖️ Licença

Este projeto é distribuído sob a licença **MIT** — veja o arquivo [LICENSE](LICENSE) para detalhes. Qualquer unidade do SUS pode instalar, utilizar e adaptar o sistema livremente, mantendo os créditos de autoria.
