# Brute Force Security Lab 🔐

Laboratório prático de auditoria de autenticação com Kali Linux, Medusa e Metasploitable 2, desenvolvido como atividade de estudos da DIO.

> **Escopo:** testes realizados somente em máquinas virtuais próprias, em uma rede isolada (Host-Only). Nenhum sistema de terceiros será alvo dos experimentos.

## 🎯 Objetivos

- Entender como funcionam tentativas automatizadas de autenticação.
- Identificar serviços expostos no ambiente de laboratório.
- Simular tentativas controladas contra o serviço FTP usando Medusa.
- Estudar enumeração de usuários e password spraying em SMB.
- Analisar os resultados e registrar medidas de prevenção.

## 🧰 Ferramentas e ambiente

| Componente | Finalidade |
|---|---|
| VirtualBox | Virtualização das máquinas |
| Kali Linux | Máquina de auditoria |
| Metasploitable 2 | Sistema intencionalmente vulnerável para laboratório |
| Nmap | Reconhecimento de hosts e serviços |
| Medusa | Auditoria controlada de autenticação |

**Rede:** Host-Only, para manter a comunicação do laboratório isolada da rede externa.

> Os endereços IP, versões e configurações efetivamente utilizados serão registrados aqui após a preparação do ambiente.

## 🧪 Etapas do laboratório

### 1. Preparação do ambiente

- [ ] Criar/configurar as máquinas virtuais.
- [ ] Configurar a rede Host-Only.
- [ ] Confirmar a conectividade entre Kali Linux e Metasploitable 2.

**Evidência:** será adicionada em `images/`.

### 2. Reconhecimento com Nmap

- [ ] Identificar o endereço IP da máquina de laboratório.
- [ ] Verificar quais serviços estão ativos.
- [ ] Registrar as portas relevantes para os testes.

**Comandos e resultados:** serão documentados após a execução.

### 3. Auditoria de autenticação FTP

**Objetivo:** avaliar, em ambiente controlado, se credenciais fracas de laboratório podem ser descobertas por tentativas automatizadas.

- [ ] Confirmar que o serviço FTP está ativo.
- [ ] Preparar uma wordlist pequena e exclusiva para o laboratório.
- [ ] Executar o teste autorizado com Medusa.
- [ ] Registrar a saída e validar o resultado sem expor credenciais desnecessariamente.

**Comando utilizado:** será inserido após a execução.

**Resultado e análise:** pendentes.

**Evidência:** `images/ftp-medusa.png` (a adicionar).

### 4. Enumeração e password spraying em SMB

**Objetivo:** compreender a enumeração de usuários e a diferença entre brute force e password spraying, usando somente contas e credenciais de teste do laboratório.

- [ ] Identificar o serviço SMB.
- [ ] Realizar enumeração dentro do escopo autorizado.
- [ ] Preparar usuários e credenciais fictícias para o teste.
- [ ] Executar uma demonstração controlada, evitando bloqueios e tentativas excessivas.
- [ ] Registrar os resultados.

**Comandos, resultado e análise:** pendentes.

**Evidência:** `images/smb.png` (a adicionar).

## 🛡️ Medidas de mitigação estudadas

As medidas serão relacionadas aos resultados observados. Entre os controles que serão avaliados:

- Utilizar senhas fortes, únicas e não previsíveis.
- Remover ou desabilitar contas padrão e desnecessárias.
- Aplicar limitação de tentativas e atrasos progressivos quando apropriado.
- Monitorar e alertar sobre falhas repetidas de autenticação.
- Restringir o acesso aos serviços por firewall e segmentação de rede.
- Desabilitar serviços e protocolos inseguros que não sejam necessários.
- Revisar permissões e políticas de autenticação do SMB.

## 📸 Evidências

As capturas de tela serão armazenadas na pasta `images/`. Serão incluídas apenas evidências relevantes, como configuração da rede, reconhecimento dos serviços e resultados dos testes.

## 📚 Conclusão e aprendizados

Esta seção será preenchida ao final do laboratório, com um resumo do que foi aprendido, dos resultados obtidos e das limitações encontradas.

## ⚠️ Uso responsável

Este projeto tem finalidade exclusivamente educacional. As técnicas são demonstradas em ambiente próprio, isolado e autorizado. Não utilize os procedimentos contra sistemas, contas ou redes de terceiros.

## 👨‍💻 Autor

Projeto desenvolvido por **falcao1387** como parte dos estudos de Cibersegurança na plataforma DIO.
