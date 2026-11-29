
# Política de Segurança

**FLUXO — v0.9.47 Public Beta**

Última revisão: 29 de novembro de 2026.

A segurança e a privacidade dos usuários são prioridades no desenvolvimento do Fluxo.

## 1. Versões suportadas

| Versão | Suporte |
| --- | --- |
| v0.9.47 Public Beta | Ativo |
| v0.9.45 Public Beta | Recomendamos atualizar |
| Versões anteriores | Sem suporte ativo |

Recomendamos utilizar a versão pública mais recente, disponibilizada exclusivamente pelo repositório oficial.

## 2. Proteção local

O Fluxo utiliza mecanismos de proteção local, incluindo:

- Proteção criptográfica fornecida pelo Windows.
- Senha de acesso opcional.
- Limitação de tentativas de acesso.
- Bloqueio automático.
- Recuperação de acesso offline.
- Backups portáteis protegidos.

> [!IMPORTANT]
> A senha de acesso ao aplicativo não constitui uma chave independente de criptografia do banco de dados. Os mecanismos de proteção local dependem também da segurança do sistema operacional e da conta do usuário.

A personalização da tela de desbloqueio não substitui os mecanismos de controle de acesso.

## 3. Reportar uma vulnerabilidade

Caso identifique uma possível vulnerabilidade de segurança, utilize o canal privado do GitHub:

[Reportar vulnerabilidade de segurança](https://github.com/ryzeek0/fluxo-desktop/security/advisories/new)

Não publique detalhes de vulnerabilidades nas Issues públicas.

Ao enviar um relato, inclua:

- Versão do aplicativo.
- Versão do Windows.
- Descrição da vulnerabilidade.
- Passos para reproduzir o problema.
- Comportamento esperado e observado.
- Possíveis impactos.
- Evidências utilizando dados fictícios.

Sempre que possível, utilize um ambiente de testes separado dos seus registros financeiros pessoais.

## 4. Escopo dos relatos

São relevantes os relatos relacionados a:

- Acesso indevido aos registros financeiros.
- Falhas nos mecanismos de autenticação e bloqueio.
- Problemas na recuperação de acesso.
- Exposição indevida de informações pessoais.
- Falhas na proteção e restauração de backups.
- Vulnerabilidades nas integrações externas.
- Abertura indevida de arquivos ou links externos.
- Falhas de segurança no instalador.
- Vulnerabilidades em dependências utilizadas pelo aplicativo.

Problemas exclusivamente visuais e sugestões de funcionalidades devem ser encaminhados pelas [Issues](https://github.com/ryzeek0/fluxo-desktop/issues).

## 5. Privacidade durante os relatos

> [!WARNING]
> Nunca compartilhe informações pessoais ou financeiras sensíveis, mesmo durante a investigação de uma possível vulnerabilidade.

Não envie:

- Senhas pessoais.
- Códigos de recuperação.
- Informações financeiras reais.
- Bancos de dados pessoais.
- Arquivos de backup reais.
- Tokens ou credenciais.
- Imagens que contenham informações sensíveis.

Utilize dados fictícios e remova informações identificáveis das evidências.

## 6. Integridade da distribuição

Os instaladores oficiais são disponibilizados na seção [Releases](https://github.com/ryzeek0/fluxo-desktop/releases).

Recomendamos verificar a integridade SHA-256 dos arquivos baixados antes da instalação.

Para a versão 0.9.47, utilize o PowerShell:

```powershell
Get-FileHash .\fluxo-0.9.47-setup.exe -Algorithm SHA256
```

Compare o resultado com o arquivo SHA256.txt disponibilizado na release correspondente.

> [!NOTE]
> O instalador ainda não possui assinatura digital. O Windows SmartScreen poderá apresentar avisos de segurança. A verificação SHA-256 não substitui uma assinatura digital.

## 7. Divulgação responsável

Solicitamos que os detalhes de vulnerabilidades não sejam divulgados publicamente antes de uma avaliação e eventual correção.

Os relatos serão analisados conforme a disponibilidade do desenvolvedor e a gravidade do problema identificado.

Não há prazo garantido para resposta ou correção.

Solicitamos que os testes sejam realizados de maneira responsável, sem acessar dados de terceiros ou comprometer sistemas sem autorização.

Não há programa de recompensa financeira por vulnerabilidades neste momento.

## 8. Atualizações de segurança

Correções de segurança poderão ser disponibilizadas em novas versões do aplicativo.

Recomendamos:

- Consultar regularmente as releases oficiais.
- Manter o Windows atualizado.
- Utilizar senhas de acesso adequadas.
- Armazenar códigos de recuperação em local seguro.
- Manter backups independentes e protegidos.
- Evitar instaladores provenientes de fontes não oficiais.
- Verificar a integridade dos arquivos distribuídos.

## 9. Estágio de desenvolvimento

O Fluxo encontra-se em fase de beta pública.

Embora existam mecanismos de proteção local, o aplicativo ainda está sujeito a testes, revisões e melhorias de segurança.

> [!WARNING]
> A versão beta pode apresentar falhas, inconsistências ou vulnerabilidades ainda não identificadas. Recomendamos utilizar dados fictícios durante os testes.

Nenhum sistema oferece garantia absoluta de segurança.

## 10. Documentação relacionada

- [Política de Privacidade](PRIVACY.md)
- [Termos de Uso](TERMS.md)
- [Licença do Fluxo](LICENSE.md)
- [Avisos de terceiros](THIRD-PARTY-NOTICES.txt)
- [Histórico de atualizações](CHANGELOG.md)

---

**F L U X O**

*Less noise. More control.*

Local-first. Independent. Free.
