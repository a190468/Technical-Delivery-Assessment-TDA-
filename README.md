# TDA – Technical and Delivery Assessment

[![Assistir ao vídeo de demonstração do TDA](media/video-capa.jpg)](media/TDA-demo-v2.0.mp4)

**▶ [Assistir ao vídeo de demonstração (1 min 30 s)](media/TDA-demo-v2.0.mp4)** · *telas da versão 2.0*

App gratuito para macOS que **organiza a avaliação técnica e de entrega de uma oportunidade de pré-venda**.

Cada projeto reúne os dados da oportunidade (cliente, número no CRM, receita, data do TDA e versão) e **12 seções** que, juntas, respondem: **vai funcionar, está otimizado, o plano de entrega está completo e cobrimos riscos, questões, premissas e dependências?**

> **Versão atual:** 2.0 · **Requisito:** macOS 11 (Big Sur) ou mais novo · **Licença:** Apache 2.0

---

## Baixar e instalar

1. Abra a página de [Releases](../../releases/latest) e baixe o arquivo **`TDA-2.0.dmg`**.
2. Abra o `.dmg` e arraste o app **TDA** para a pasta **Aplicativos**.
3. Abra o app. Como ele ainda não é assinado com certificado de desenvolvedor nem notarizado pela Apple (assinatura *ad-hoc*), o macOS pode bloquear a primeira abertura. Para liberar:
   - clique com o botão direito no app, escolha **Abrir** e confirme; **ou**
   - no Terminal: `xattr -dr com.apple.quarantine /Applications/TDA.app`

Na primeira execução, o app cria um banco vazio com um projeto de exemplo (*Exemplo – BIP – Banco de ideias e projetos*), que pode ser excluído. Os dados ficam em `~/Library/Application Support/TDA/TDA.sqlite`.

**Conferir o download (SHA-256):**

```
182859ffded17a66a4ef30b8f6a8a9e10a466e1ff470c22730fbb5b138452304  TDA-2.0.dmg
```

```bash
shasum -a 256 TDA-2.0.dmg
```

---

## O que o app faz

| Pergunta | Como o app responde |
|---|---|
| **Quais TDAs estão em andamento?** | O **Portfólio** mostra total de projetos, favoritos, projetos completos e receita somada, com a barra de preenchimento (x/12) de cada projeto. |
| **O que o projeto entrega?** | Seções de texto livre para **Definição**, **Escopo** e **Contexto do sistema**. |
| **Vai funcionar?** | Listas de **Requisitos** não funcionais e funcionais, **Visão geral da arquitetura** e **Decisões** de arquitetura. |
| **O que pode dar errado?** | **Viabilidade (RAID):** Riscos, Premissas, Questões e Dependências, com impacto, contingência e responsável. |
| **O que mudou e quem mudou?** | **Revisões** registra automaticamente cada inclusão, alteração ou exclusão, com data, versão, descrição e autor. |

Outros recursos: **busca** e **favoritos**, **ajuda por seção** com perguntas-guia e exemplos, **comentários** em cada registro, **backup automático** diário (com backup manual e restauração) e **relato de bug** por e-mail.

**Idioma:** o app funciona em **português** ou em **inglês**. O botão **PT/EN** no canto superior direito troca o idioma na hora, e a escolha fica salva.

### Seções do TDA

| Grupo | Seções |
|---|---|
| Visão geral | Resumo |
| Projeto | Definição · Escopo · Contexto do sistema |
| Requisitos | Não funcionais · Funcionais |
| Arquitetura | Visão geral · Decisões |
| Viabilidade (RAID) | Riscos · Premissas · Questões · Dependências |
| Controle | Revisões |

### Seus dados

Tudo fica **no seu Mac**, num banco SQLite em `~/Library/Application Support/TDA/`. Os backups ficam em `~/Library/Application Support/TDA/Backups` (os 20 mais recentes). O relato de bug apenas abre o seu app de e-mail com a mensagem pronta; o envio é feito por você.

---

## Documentação

| Documento | Arquivo |
|---|---|
| **Manual do usuário** (v2.0): tela principal, projetos, as 12 seções, configurações, backup e restauração, atalhos e situações comuns | [PDF](docs/Manual-do-usuario-v2.0.pdf) |

---

## Licença

Distribuído sob a [Licença Apache 2.0](LICENSE).
