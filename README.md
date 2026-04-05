🏗️ Diagrama de Arquitetura do Sistema

O diagrama de arquitetura apresenta a estrutura geral do sistema e a interação entre seus componentes principais:

Frontend Web (HTML/CSS/JS): Responsável pela interface do usuário e envio de requisições HTTP.
Backend (Node.js): Camada de processamento onde estão implementadas as regras de negócio.
Módulo de Monitoramento FinOps: Responsável pela coleta de métricas de uso, incluindo:
CPU
Memória RAM
Tempo de execução
Cálculo de custos operacionais
Serviço de Autenticação (Firebase Auth): Gerencia a autenticação e identificação dos usuários.
Banco de Dados (SQLite): Armazena métricas coletadas e custos calculados.

O fluxo do sistema envolve requisições do frontend para o backend, envio de métricas ao módulo FinOps e persistência dos dados no banco.

🗃️ Diagrama de Classes (Banco de Dados)

O diagrama de classes representa a estrutura das entidades do sistema e seus relacionamentos:

Usuário (Usuario):
id: identificador único
nome: nome do usuário
email: email
tipo: perfil (ex: administrador)
Registro de Operação (RegistroOperacao):
id: identificador
tempoCPUHoras: uso de CPU
ramGB: uso de memória
tempoRAMSegundos: tempo de uso da RAM
custoCPU: custo de CPU
custoRAM: custo de RAM
custoTotal: custo total da operação
dataHora: timestamp da execução

📌 Relacionamento:

Um usuário pode realizar várias operações (1:N), sendo cada operação registrada com suas métricas e custos.
👤 Diagrama de Caso de Uso

O diagrama de caso de uso representa as funcionalidades disponíveis para o usuário do sistema:

Ator: Administrador
Sistema: Sistema Alumni (FinOps)
Funcionalidades principais:
Visualizar custos: Exibe os custos operacionais gerados.
Consultar histórico: Permite acesso a registros anteriores.
Analisar consumo: Fornece insights sobre uso de recursos (CPU, RAM, etc.).

Esse diagrama evidencia como o usuário interage com o sistema para monitoramento e tomada de decisão baseada em custos.
