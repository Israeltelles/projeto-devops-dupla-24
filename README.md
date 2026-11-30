# Projeto DevOps: dupla-24

Site: https://israeltelles.github.io/projeto-devops-dupla-24
Status: /status.html

Imagem: ghcr.io/israeltelles/projeto-devops-dupla-24

## O fluxo completo

O desenvolvedor envia alterações para o GitHub.
O GitHub Actions executa os testes automatizados.
Após a criação de uma tag, a imagem Docker é construída.
A imagem é publicada no GitHub Container Registry.
O contêiner utiliza a versão publicada da API.

## Linha do tempo

- v1: primeira versão funcional da API.
- v2: alteração da porta, causando falha na comunicação.
- v3: versão corrigida após o rollback do código.

## O que os testes não pegaram

Os testes automatizados não identificaram a alteração incorreta da porta, pois verificavam o funcionamento da aplicação sem validar a comunicação pela porta utilizada pelo contêiner. Um teste de integração verificando a API pela porta publicada poderia detectar o problema.

## Quem fez o quê

Aluno A: configuração da página de status, verificação da visibilidade da imagem, rollback do repositório e documentação.

Aluno B: configuração do workflow de publicação das imagens, publicação das versões v1 e v2 e simulação da falha.# projeto-devops-dupla-24
Projeto acadêmico de Computação em nuvem e DevOps
