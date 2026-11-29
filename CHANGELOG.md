
# Changelog

Todas as alterações relevantes do Fluxo serão documentadas neste arquivo.

## [0.9.47 — Revisão 2] — 29/11/2026

### Qualidade e estabilidade
- Revisão e organização dos módulos TypeScript e React.
- Redução das ocorrências do ESLint para zero no ciclo de estabilização.
- Revisão preliminar das proteções IPC.
- Suíte com 92 testes automatizados.
- 76 testes financeiros e 16 testes de segurança.

### Precisão financeira
- Correções nas previsões financeiras recorrentes.
- Correção de vencimentos em meses mais curtos.
- Ampliação dos testes de regressão financeira.

### FLUXO Nature
- Substituição das paisagens anteriores por 13 fotografias do Wikimedia Commons.
- Otimização das imagens para WebP.
- Inclusão dos créditos e licenças individuais.
- Remoção das 21 paisagens procedurais.
- Remoção das miniaturas e prévias nas configurações.
- Preservação dos modos Imersivo, Split View e Minimalista.
- Preservação da importação de imagens pessoais.

### Distribuição
- Otimização do empacotamento.
- Exclusão de backups e compilações antigas do pacote.
- Instalador de aproximadamente 138,5 MiB.
- Atualização do SHA256.txt.
- Inclusão do NATURE-CREDITS.md.
- Atualização da release existente pelo GitHub CLI.
- Preservação da versão pública e da tag v0.9.47.

### Limitações e pendências
- Instalador sem assinatura digital.
- Possíveis avisos do Windows SmartScreen.
- Revisão integral das licenças em acompanhamento.
- Validação isolada da restauração de backups pendente.
- Auditoria completa de segurança ainda não realizada.

---


## [0.9.47] — Public Beta

### Interface e experiência do usuário
- Reformulação da dashboard com melhor hierarquia visual.
- Reorganização dos indicadores de entradas, saídas e resultado mensal.
- Melhor aproveitamento do espaço disponível na janela.
- Dashboard otimizada para utilização sem rolagem em resolução adequada.
- Padronização de ícones, botões, seletores e animações.
- Refinamento das transições entre páginas.
- Reorganização das configurações com navegação por categorias.
- Melhorias na apresentação dos gráficos financeiros.
- Novo sistema visual de notificações com indicadores de sucesso, erro, alerta e informação.
- Remoção de notificações visuais duplicadas.

### Inicialização e personalização
- Reformulação completa da tela de desbloqueio.
- Adição dos estilos Imersivo, Split View e Minimalista.
- Suporte a imagens personalizadas do computador.
- Alternância de paisagens entre inicializações.
- Opção de paisagem fixa ou fundo sólido.
- Personalização da posição do formulário.
- Controle de escurecimento e desfoque.
- Pré-visualização da tela de desbloqueio nas configurações.
- Refinamento da animação de introdução.
- Melhoria da transição entre desbloqueio e dashboard.
- Correções na persistência das preferências de inicialização.

### Carteiras e disponibilidade financeira
- Separação manual entre dinheiro próprio e crédito bancário.
- Classificação de carteiras de débito, crédito ou recursos mistos.
- Confirmação manual de saldos e limites.
- Indicadores de dinheiro livre, comprometido e reservado.
- Exibição independente do crédito disponível e utilizado.
- Identificação de déficit financeiro estimado.
- Indicador visual de utilização do crédito.
- Simulador de compras à vista.
- Reformulação do gerenciamento de carteiras.
- Navegação por abas de disponibilidade, histórico e configurações.
- Carrossel de carteiras na dashboard.
- Confirmação financeira opcional durante o cadastro.
- Preservação das cores e identidades visuais das instituições bancárias.

### Planejamento e análise financeira
- Reorganização do planejamento por categorias.
- Separação entre assinaturas, metas, transferências e parcelamentos.
- Formulário de novo planejamento independente.
- Melhoria na seleção de períodos da análise financeira.
- Refinamento dos gráficos e indicadores.
- Melhor organização das informações de previsão financeira.
- Padronização visual dos campos de seleção.

### Janela e comportamento
- Controles de janela disponíveis na tela de desbloqueio.
- Melhorias na minimização, maximização e restauração.
- Minimização mantém o aplicativo na barra de tarefas.
- Fechamento para a bandeja do sistema permanece opcional.
- Melhor adaptação a diferentes dimensões de janela.

### Correções
- Correção de sobreposições entre componentes da dashboard.
- Correção do dimensionamento dos indicadores financeiros.
- Correção de recortes em cards, gráficos e calendário.
- Redução de rolagens desnecessárias.
- Correção de inconsistências visuais durante a navegação.
- Correção da abertura automática do gerenciamento após criar uma carteira.
- Melhoria da exibição de múltiplas carteiras na dashboard.
- Correção das bordas e do recorte contínuo do Split View.
- Ajustes de contraste, alinhamento e espaçamento.

### Distribuição
- Atualização da versão pública para 0.9.47.
- Novo instalador para Windows x64.
- Atualização das notas de lançamento.
- Continuidade da distribuição gratuita pelo GitHub.

### Limitações conhecidas
- Os indicadores de disponibilidade dependem de confirmações manuais.
- Saldos, compromissos e reservas não são sincronizados automaticamente.
- Crédito disponível não representa dinheiro próprio.
- Controle automatizado de faturas ainda em desenvolvimento.
- Instalador ainda sem assinatura digital.
- Possíveis avisos do Windows SmartScreen.
- Atualizações consultadas manualmente.
- Possibilidade de bugs e inconsistências durante a beta.
- Validação técnica e revisão de segurança e licenciamento em acompanhamento.

---

## [0.9.45] — Public Beta Distribution

### Distribuição
- Preparação da primeira distribuição pública do Fluxo.
- Instalador personalizado para Windows x64.
- Aviso de versão beta durante a instalação.
- Correção da codificação de caracteres do instalador.
- Geração de arquivo SHA-256 para verificação de integridade.
- Identificação Public Beta nas configurações.

### Suporte e comunidade
- Integração com o repositório oficial no GitHub.
- Acesso à central de relatos de bugs e sugestões.
- Consulta manual de novas versões.
- Canal privado para relatos de vulnerabilidades.

### Segurança e privacidade
- Abertura de links oficiais por meio de endereços autorizados.
- Atualização da documentação interna de privacidade e termos.
- Acesso aos documentos oficiais pelas configurações.
- Revisão preliminar do conteúdo distribuído.
- Atualização do inventário de licenças de terceiros.

### Validação técnica
- 33 testes financeiros automatizados aprovados.
- Nenhuma vulnerabilidade reportada na auditoria npm de produção.
- Verificação preliminar de arquivos sensíveis e credenciais.
- Validação da integridade SHA-256 do instalador.
- Teste de recuperação de acesso offline.
- Teste de instalação no Windows.

### Limitações conhecidas
- Instalador ainda sem assinatura digital.
- Possíveis avisos do Windows SmartScreen.
- Seis alertas moderados na cadeia de dependências de compilação.
- Revisão de segurança e licenciamento ainda em acompanhamento.
- Atualizações consultadas manualmente.
- Possibilidade de bugs e inconsistências durante a beta.

---

**F L U X O**

*Less noise. More control.*
