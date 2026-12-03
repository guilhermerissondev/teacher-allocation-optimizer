<p align="center"><img src="docs/assets/banner.png" alt="teacher-allocation-optimizer — Ferramenta de Alocação Docente com OR-Tools CP-SAT e FastAPI." width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12%2B-123F8F?style=flat-square&labelColor=1B2632" alt="Python 3.12+"/>
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&labelColor=1B2632" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Solver-OR--Tools%20CP--SAT-2563EB?style=flat-square&labelColor=1B2632" alt="OR-Tools CP-SAT"/>
  <img src="https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-3B82F6?style=flat-square&labelColor=1B2632" alt="React + TypeScript"/>
  <img src="https://img.shields.io/badge/License-MIT-475569?style=flat-square&labelColor=1B2632" alt="MIT License"/>
</p>

<p align="center">Read in <a href="README.md">English</a></p>

<p align="center"><img src="docs/assets/hld-light.png" alt="Arquitetura de alto nível" width="100%"></p>

# Ferramenta de Alocação Docente — versão 2.0

Versão de produção local para operação individual em Windows e apresentação executiva. O pacote reúne validação da planilha, alocação CP-SAT auditável, Dashboard, Insights e um motor secundário isolado para simulação de cenários.

A versão 2.0 torna o critério de elegibilidade uma escolha do usuário na importação: perfil da disciplina, cluster com perfil preferencial ou cluster puro. O padrão continua sendo perfil da disciplina, idêntico à versão 1.0.

## Experimente com dados sintéticos

[Abra a demonstração do módulo 52](https://guilhermerissondev.github.io/demo/teacher-allocation/#/dashboard) para explorar uma rodada já processada com uma base sintética. Para executar uma nova otimização, use a aplicação local e a [planilha de exemplo](exemplos/BASE_DEMONSTRACAO_ANONIMIZADA_M52.xlsx).

A API em FastAPI valida a planilha antes de iniciar a alocação. O motor CP-SAT combina o critério de elegibilidade escolhido com disponibilidade e limites de carga. Se um docente estiver disponível apenas pela manhã, uma oferta à noite precisa de outro candidato elegível. Depois da otimização, a auditoria confere conflitos e carga horária. O painel mostra a cobertura e as ofertas que precisam de revisão.

## Início rápido no Windows

1. Instale Python 3.12 ou 3.13 estável, 64 bits.
2. Execute `OPTIMAL.bat`. Ele verifica as dependências da máquina e, quando falta alguma, pergunta se deve instalá-la antes de iniciar.
3. O navegador abrirá em `http://127.0.0.1:8000`.

Quem preferir os passos separados executa `scripts\instalar.ps1` uma única vez e depois `iniciar.ps1`.

No pacote de distribuição o frontend já vem compilado e a aplicação roda somente com Python. Num clone deste repositório, não: `frontend/dist` é artefato de build e fica fora do controle de versão. Na primeira execução o `OPTIMAL.bat` compila a interface sozinho e regera o manifesto de integridade — isso exige Node.js 20.19+, 22.12+ ou superior instalado. Quem preferir compilar antes executa `scripts\construir_frontend.ps1`.

## Fluxo de uso

1. Em **Processamento**, selecione explicitamente o módulo e o critério de elegibilidade, e envie a planilha.
2. Corrija bloqueios ou confirme ressalvas da validação.
3. Execute o motor principal e acompanhe validação, otimização, auditoria e publicação da rodada-base.
4. Consulte **Dashboard** e **Insights** usando somente resultados publicados.
5. Em **Cenários**, crie uma simulação isolada, altere premissas, reprocesse, compare e promova somente quando os guardrails aprovarem. A promoção torna o cenário a referência oficial do módulo; a rodada-base não é oficial por si só.

## Arquitetura do pacote

```text
teacher-allocation-optimizer/
├── backend/              API FastAPI, SQLite e orquestração
├── frontend/             React/TypeScript e build pronto em dist/
├── engines/primary/      solver principal preservado
├── engines/scenarios/    solver secundário exclusivo de cenários
├── docs/                 documentação executiva, funcional e técnica
├── scripts/              instalação e testes
├── data/                 marcador; dados reais ficam fora do pacote
├── executar.py           launcher local de produção
└── iniciar.ps1           atalho de execução no Windows
```

Os motores são deliberadamente separados. A aba Cenários nunca modifica nem substitui automaticamente o solver principal.

## Documentação

Comece por [Visão executiva](docs/00_VISAO_EXECUTIVA.md) e [Instalação e operação](docs/06_INSTALACAO_E_OPERACAO.md). As regras de negócio, arquitetura, solvers, API, interface, segurança, homologação e solução de problemas estão detalhadas no diretório `docs`.

## Segurança

Esta versão foi desenhada para uso local em `127.0.0.1`. Ela não possui autenticação nem TLS e não deve ser publicada em rede. Planilhas e resultados podem conter dados pessoais; consulte a documentação de segurança antes de copiar, compartilhar ou reter os artefatos.

## Verificação

```powershell
.\scripts\testar.ps1
```

O release registra versão, testes, hashes e limitações conhecidas nos documentos de qualidade e homologação. Consulte também as [evidências de QA](docs/evidencias/README.md) e os [avisos de terceiros](THIRD_PARTY_NOTICES.md).

Para conferir se nenhum arquivo do pacote foi alterado depois da homologação:

```powershell
python .\scripts\integridade_release.py --verificar
```
