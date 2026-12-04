# dio-ciberseguranca-ransomware-keylogger

Este projeto foi desenvolvido como parte do bootcamp de Cybersecurity da DIO, com o objetivo de aplicar na prática conceitos de análise de malwares, criptografia simétrica e segurança defensiva utilizando **Python**. A atividade consiste em simular o funcionamento básico de um **ransomware** (criptografia de arquivos dentro de um diretório de teste com `Fernet` e geração de nota de resgate) e de um **keylogger** (captura de teclas pressionadas com `pynput` e registro em arquivo de log local).

O objetivo é demonstrar, em um ambiente totalmente controlado e isolado, como essas técnicas operam em nível de código e como mecanismos de defesa (como antivírus/EDR, controle de permissões e backups) atuam para detectar, prevenir e mitigar esses cenários.

## 🎯 Objetivos

- Compreender o funcionamento prático de criptografia simétrica aplicada a arquivos em laboratório
- Entender como eventos de teclado são capturados e formatados em logs por um keylogger
- Praticar a manipulação de arquivos e diretórios em Python em um ambiente seguro
- Observar o comportamento defensivo do sistema operacional/antivírus e documentar contramedidas

## 🛠️ Ferramentas e bibliotecas utilizadas

- **Python 3** – linguagem utilizada no desenvolvimento dos scripts de simulação
- **Biblioteca `cryptography` (`Fernet`)** – para geração de chave (`Fernet.generate_key()`) e criptografia simétrica (`Fernet.encrypt()`) dos arquivos de teste
- **Módulo `os`** – para percorrer diretórios (`os.walk`) e montar caminhos de arquivos (`os.path.join`)
- **Biblioteca `pynput` (`keyboard`)** – para escutar eventos de teclas pressionadas (`keyboard.Listener`) e tratar teclas especiais
- **Ambiente local isolado** – pasta de testes dedicada e arquivos fictícios para validação segura

## 🧪 Ambiente de testes

> ⚠️ Este projeto foi executado exclusivamente em ambiente de laboratório controlado, utilizando arquivos fictícios criados para fins de estudo. Nenhum sistema real, arquivo pessoal ou dispositivo de terceiros foi afetado.

- **Alvo do ransomware:** diretório isolado `test_files/`
- **Saída da criptografia:** chave simétrica em `chave.key` e nota em `LEIA ISSO.txt`
- **Saída do keylogger:** registro das teclas capturadas em `log.txt` (codificação `utf-8`)

## 📋 Etapas realizadas

1. Criação da pasta isolada `test_files/` com arquivos fictícios para os testes de criptografia
2. Implementação do script de ransomware com geração/leitura de chave (`chave.key`), varredura de arquivos (ignorando `ransomware.py` e `.key`), criptografia com `Fernet` e criação do arquivo `LEIA ISSO.txt`
3. Implementação do script de keylogger com `pynput.keyboard.Listener`, filtragem de teclas modificadoras (`ignorar`), formatação de teclas especiais (`space`, `enter`, `tab`, `backspace`, `esc`) e gravação em `log.txt`
4. Execução dos scripts no ambiente de laboratório e validação dos resultados gerados
5. Coleta de evidências (prints) e documentação das medidas de prevenção e defesa

## 💻 Exemplo de execução

**Instalação das dependências:**

```powershell
py -m pip install cryptography pynput
```

1. Simulação de Ransomware:

Execução do script de criptografia sobre os arquivos da pasta test_files/:

```PowerShell
py ransomware.py
(O script gera o arquivo chave.key, criptografa os arquivos encontrados em test_files/ e cria LEIA ISSO.txt.)
```

2. Simulação de Keylogger:

Execução do script de monitoramento de teclas com pynput:

```PowerShell
py keylogger.py
(O script grava os caracteres digitados em log.txt e trata teclas especiais como espaço, quebra de linha, tabulação, backspace e ESC, ignorando modificadores como Shift, Ctrl, Alt, Caps Lock e Cmd.)
```

## 📎 Resultados
- Ransomware: A execução percorreu o diretório test_files/, gerou a chave em chave.key, criptografou os arquivos-alvo utilizando Fernet e gerou a mensagem de resgate em LEIA ISSO.txt, demonstrando o impacto da criptografia não autorizada sobre dados.

![Criptografado](screenshots/encrypt.jpeg)

- Keylogger: O listener da biblioteca pynput capturou corretamente os caracteres alfanuméricos e teclas especiais em log.txt, ignorando teclas de controle configuradas no conjunto ignorar, evidenciando o risco de exposição de informações digitadas caso um processo malicioso obtenha execução no sistema.

![Teste](screenshots/teste_whatsapp.jpeg)
![TXT](screenshots/txt_keylogger.jpeg)

## 🛡️ Medidas de Prevenção e Defesa
Backups regulares, versionados e isolados (regra 3-2-1): fundamental para restaurar arquivos após incidentes de ransomware sem depender de chaves ou pagamento de resgate.

Antivírus e soluções EDR ativos: detecção comportamental de processos que alteram múltiplos arquivos em sequência ou registram hooks/listeners de teclado.

Princípio do menor privilégio e controle de execução: restringir permissões de escrita em pastas sensíveis e bloquear a execução de scripts não confiáveis.

Higiene digital e prevenção de acesso inicial: evitar execução de arquivos de origem duvidosa, manter o sistema atualizado e utilizar autenticação forte.

### ⚠️ Aviso Legal
Este projeto tem finalidade exclusivamente educacional, desenvolvido em ambiente de laboratório próprio e isolado. O desenvolvimento ou uso de malwares, ransomwares ou ferramentas de captura de teclas sem autorização expressa é crime previsto em lei (Lei nº 12.737/2012 e Lei Geral de Proteção de Dados). O autor não se responsabiliza pelo uso indevido das informações aqui apresentadas.

### 👤 Autor
Projeto desenvolvido por Gustavo Bueno como parte do bootcamp de Cybersecurity da DIO.
