# 🐧 Linux Learning Lab

**Laboratório virtual para aprendizagem prática de comandos e administração básica do Linux.**

O Linux Learning Lab é um projeto educacional que proporciona um ambiente controlado para aprender Linux pelo terminal. O projeto está sendo desenvolvido de forma incremental, começando por atividades executáveis antes da automação completa da máquina virtual.

## 🎯 Objetivos

- Ensinar comandos Linux por meio de desafios práticos.
- Desenvolver habilidades de gerenciamento de arquivos e diretórios.
- Introduzir usuários, grupos e permissões.
- Automatizar a preparação, verificação e recuperação das atividades.
- Permitir futuramente o acompanhamento individual dos estudantes.

## ⚙️ Tecnologias previstas

| Tecnologia | Finalidade |
|---|---|
| Ubuntu Server 24.04 LTS | Sistema operacional-alvo |
| Oracle VirtualBox | Virtualização planejada |
| Bash | Scripts e ferramenta de controle |
| Git e GitHub | Controle de versão |
| ShellCheck | Análise estática dos scripts |

## 🖥️ Modelo de laboratório planejado

Cada participante deverá receber uma cópia independente da máquina virtual. O modelo prevê uma conta neutra \`aluno\`, uma conta administrativa \`professor\` e cenários didáticos próprios. A criação e o isolamento dessas contas ainda não estão implementados.

## 📚 Conteúdo didático

| Nível | Conteúdo |
|---|---|
| 01 | Navegação, listagem, criação de diretórios e arquivos e cópia |
| 02 | Criação e edição de arquivos |
| 03 | Movimentação, cópia e remoção |
| 04 | Localização e organização |
| 05 | Usuários, grupos e permissões |

## 🚀 Primeira atividade — Primeiros passos

A atividade 01 é o primeiro módulo funcional do projeto. Ela pratica \`pwd\`, \`ls\`, \`mkdir\`, \`touch\` e \`cp\`.

### Requisitos

- Linux com Bash.
- Git instalado.
- Conta de usuário comum; não é necessário executar como root.

### Executar

Clone o repositório e entre na pasta:

\`\`\`bash
git clone https://github.com/jphs682/linux-learning-lab.git
cd linux-learning-lab
git switch feature/atividade-01
\`\`\`

Prepare a área de trabalho:

\`\`\`bash
bash comandos/labctl iniciar 01
\`\`\`

Leia o desafio em [Atividade 01 — Primeiros passos](atividades/01-primeiros-passos/README.md). Depois, confira seu resultado:

\`\`\`bash
bash comandos/labctl verificar 01
\`\`\`

Comandos disponíveis nesta versão:

\`\`\`bash
bash comandos/labctl ajuda
bash comandos/labctl versao
bash comandos/labctl status
bash comandos/labctl iniciar 01
bash comandos/labctl verificar 01
bash comandos/labctl dicas 01
bash comandos/labctl restaurar 01
\`\`\`

A área de trabalho é criada em \`~/linux-learning-lab/atividade-01\`. A restauração remove somente essa área gerenciada e pede confirmação.

## 🔐 Segurança e limites atuais

- Os comandos são executados como usuário comum; não use \`sudo\` para realizar a atividade.
- A área de trabalho é criada com permissão restrita ao usuário.
- O comando de restauração verifica um marcador próprio antes de remover a área de trabalho e pede confirmação.
- O verificador avalia a estrutura final, não registra os comandos digitados nem a ordem de execução.
- Esta etapa ainda não cria usuários Linux, não configura ACL, não implementa relatórios e não prepara a VM.

## 🧪 Testes

Consulte [Procedimento de teste manual da atividade 01](docs/teste-atividade-01.md).

## 🗺️ Próximas etapas

- [x] Criar a primeira atividade prática e seu verificador básico.
- [x] Criar a primeira versão do comando \`labctl\`.
- [ ] Testar a atividade em Ubuntu Server 24.04 LTS.
- [ ] Adicionar testes automatizados e análise ShellCheck.
- [ ] Implementar instalação e configuração da VM.
- [ ] Criar contas e isolamento dos cenários.
- [ ] Implementar acompanhamento, histórico e relatórios.
- [ ] Preparar snapshots e distribuição das cópias da VM.

## 🎓 Finalidade educacional

Projeto de apoio ao ensino de Sistemas Operacionais, com foco na prática de Linux e na administração básica do sistema.

---

**Linux Learning Lab** — Aprender Linux praticando.
